# paging_init 정리
목차
---
* [build_mem_type_table](https://github.com/iamroot11B/linux_stable_3_14_4/wiki/paging_init-%EC%A0%95%EB%A6%AC#build_mem_type_table)  
* [prepare_page_table](https://github.com/iamroot11B/linux_stable_3_14_4/wiki/paging_init-%EC%A0%95%EB%A6%AC#prepare_page_table)   
* [map_lowmem](https://github.com/iamroot11B/linux_stable_3_14_4/wiki/paging_init-%EC%A0%95%EB%A6%AC#map_lowmem)   
* [dma_contiguous_remap](https://github.com/iamroot11B/linux_stable_3_14_4/wiki/paging_init-%EC%A0%95%EB%A6%AC#dma_contiguous_remap)   
* [kmap_init](https://github.com/iamroot11B/linux_stable_3_14_4/wiki/paging_init-%EC%A0%95%EB%A6%AC#kmap_init)   
* [tcm_init](https://github.com/iamroot11B/linux_stable_3_14_4/wiki/paging_init-%EC%A0%95%EB%A6%AC#tcm_init)   
* [bootmem_init](https://github.com/iamroot11B/linux_stable_3_14_4/wiki/paging_init-%EC%A0%95%EB%A6%AC#bootmem_init)   
* [__flush_dcache_page](https://github.com/iamroot11B/linux_stable_3_14_4/wiki/paging_init-%EC%A0%95%EB%A6%AC#__flush_dcache_pagenull-empty_zero_page)    
 
정리
---
##build_mem_type_table()  

 mem_types 배열 초기화. arm 버전과, 메모리 타입에 따라 mem_types의 캐시 정책 설정. 메모리 타입에 따라서 섹션(Section 또는 L1 또는 PMD), 테이블 엔트리 (L2 또는 PTE), 도메인(domain) 에 대한 보호 설정을 해줌  


##prepare_page_table()
사용자 영역(0x0000_0000 ~ (0xC000_0000 - 0x100_0000)), module area(0xBF00_0000), memblock.memory[0]를 제외한 vmalloc 시작직전(vmalloc 더미 포함) 영역 초기화 및 캐쉬 클린   
>코드분석   
>```c    
static inline void prepare_page_table(void)
{
        unsigned long addr;
        phys_addr_t end;
        for (addr = 0; addr < MODULES_VADDR; addr += PMD_SIZE)
                pmd_clear(pmd_off_k(addr));
#ifdef CONFIG_XIP_KERNEL
        /* The XIP kernel is mapped in the module area -- skip over it */
        addr = ((unsigned long)_etext + PMD_SIZE - 1) & PMD_MASK;
#endif
        for ( ; addr < PAGE_OFFSET; addr += PMD_SIZE)
                pmd_clear(pmd_off_k(addr));
```
>0 ~ MODULES_VADDR(0xC000_0000 - 0x100_0000)만큼 pmd table Clear을 초기화 한 뒤, mmu dcache Clear(clean_pmd_entry함수)를 수행해 준다. 여기서 pgd_t 엔트리가 엔트리(1MB) 배열 2개이므로 2MB 단위(PMD_SIZE)로 증가한다.   
>CONFIG_XIP_KERNEL설정일 경우 MODULE_VADDR영역에 XIP Kernel이 맵핑되어 해당 영역의 초기화를 건너뛴다. 해당 설정이 되어있지 않으므로 우리는 PAGE_OFFSET(0xC000_0000)까지 초기화를 수행한다.   
>>```c
#define pmd_clear(pmdp)         \
   do {                \
        pmdp[0] = __pmd(0); \
        pmdp[1] = __pmd(0); \
        clean_pmd_entry(pmdp);  \
    } while (0) 
```
>>pmd의 경우 원래대로라면 1MB의 크기가 정상이다. 하지만 리눅스의 경우 리눅스 페이지 테이블과 하드웨어용 페이지 테이블로 나누어 page flag를 관리하게 된다. 이러한 이유로 pmd의 크기가 1MB가 아닌 2MB로 설정되어 있어 pmd_clear가 위와 같이 수행된다.   
>>>```c
static inline void clean_pmd_entry(void *pmd)
{   
    const unsigned int __tlb_flag = __cpu_tlb_flags;
    /*!
     * if (tlb_flag(TLB_DCLEAN))
     *   asm("mcr p15 , 0, %0 , c7, c10 , 1 @ flush_pmd" "r" (pmd) "cc");
     * if (tlb_flag(TLB_L2CLEAN_FR))
     *   asm("mcr p15 , 1, %0, c15 , c9, 1 @ L2 flush_pmd" "r" (pmd) "cc");
     */
    tlb_op(TLB_DCLEAN, "c7, c10, 1  @ flush_pmd", pmd);
    tlb_l2_op(TLB_L2CLEAN_FR, "c15, c9, 1  @ L2 flush_pmd", pmd);
}
>>>```
>>>가상 주소인 pmd에 해당하는 MMU의 D-Cache 라인을 클린(clean)시킨다. tlb_l2_op의 경우 L2 캐쉬가 있을 경우에만 실행되므로, 실행되지 않는다.    
>   
>```c
        /*
         * Find the end of the first block of lowmem.
         */
        end = memblock.memory.regions[0].base + memblock.memory.regions[0].size;
        if (end >= arm_lowmem_limit)
                end = arm_lowmem_limit;
        /*
         * Clear out all the kernel space mappings, except for the first
         * memory bank, up to the vmalloc region.
         */
        for (addr = __phys_to_virt(end); addr < VMALLOC_START; addr += PMD_SIZE)
                pmd_clear(pmd_off_k(addr));
}
>```
> memblock.memory의 첫번째 블럭을 제외하고 vmalloc 시작부분까지 clear해 줍니다. 여기서 첫번째 블럭의 끝이 zone_nomal의 끝(highmem 시작)을 넘는다면 highmem시작부터 지워주도록 end값을 조절해 줍니다. vmalloc 시작점과 lowmem의 끝 사이에는 완충공간(vmalloc 더미=8Mb)이 있는데, 이 영역까지 초기화를 진행해 줍니다.   
>>현 시점에 Dcache and Icache 및 TLB는 ON 되어있는 상태임. 때문에 pmd_clear 는pgd 가 가리키는 pmd의 값을 0으로 바꿔주고 Dcache clean   

##map_lowmem()  

##dma_contiguous_remap()  

##kmap_init()  

##tcm_init()  

>   
>top_pmd = pmd_off_k(0xffff0000)  

##zero_page = early_alloc(PAGE_SIZE)  

##bootmem_init()  

>   
>empty_zero_page = virt_to_page(zero_page)  

##__flush_dcache_page(NULL, empty_zero_page)  