# paging_init 정리
-목차   
* [build_mem_type_table]()  
* [prepare_page_table]()   
* [map_lowmem]()   
* [dma_contiguous_remap]()   
* [kmap_init]()   
* [tcm_init]()   
* [bootmem_init]()   
* [__flush_dcache_page]()    
--- 
정리
##build_mem_type_table()  

 mem_types 배열 초기화. arm 버전과, 메모리 타입에 따라 mem_types의 캐시 정책 설정. 메모리 타입에 따라서 섹션(Section 또는 L1 또는 PMD), 테이블 엔트리 (L2 또는 PTE), 도메인(domain) 에 대한 보호 설정을 해줌  


##prepare_page_table()
```c    
static inline void prepare_page_table(void)
{
        unsigned long addr;
        phys_addr_t end;

        /*
         * Clear out all the mappings below the kernel image.
         */
        /*!
         * 0 ~ (0xC0000000 - 0x1000000)만큼 pmd table Clear, mmu dcache Clear
         * pgd_t 엔트리가 엔트리(1MB) 배열 2개이므로 2MB 단위(PMD_SIZE)로 증가 
         */
        for (addr = 0; addr < MODULES_VADDR; addr += PMD_SIZE)
                pmd_clear(pmd_off_k(addr));

#ifdef CONFIG_XIP_KERNEL
        /* The XIP kernel is mapped in the module area -- skip over it */
        addr = ((unsigned long)_etext + PMD_SIZE - 1) & PMD_MASK;
#endif
        for ( ; addr < PAGE_OFFSET; addr += PMD_SIZE)
                pmd_clear(pmd_off_k(addr));

        /*
         * Find the end of the first block of lowmem.
         */
        end = memblock.memory.regions[0].base + memblock.memory.regions[0].size;
        /*! 
         * arm_lowmem_limit = high_memory 시작주소 - 1
         * high_memory = high_memory 시작주소
         */
        if (end >= arm_lowmem_limit)
                end = arm_lowmem_limit;
        /*
         * Clear out all the kernel space mappings, except for the first
         * memory bank, up to the vmalloc region.
         */
        /*!
         * VMALLOC 더미(highmem 시작부터 +8Mb까지) 지움
         */
        for (addr = __phys_to_virt(end);
             addr < VMALLOC_START; addr += PMD_SIZE)
                pmd_clear(pmd_off_k(addr));
        /*! ARM11B 20150124 start
         * 현 시점에 Dcache and Icache 및 TLB는 ON 되어있는 상태임. 
         * 때문에 pmd_clear 는pgd 가 가리키는 pmd의 값을 0으로 바꿔주고 Dcache clean 
         */
}
```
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