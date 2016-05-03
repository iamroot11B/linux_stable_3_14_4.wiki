#Home
```
iamroot 11차 B조 github wiki
linux kernel 3.14.4 version 분석중
```

## 후기
[2015년 06월 27일 후기](https://github.com/iamroot11B/linux_stable_3_14_4/wiki/15.06.27-study-%ED%9B%84%EA%B8%B0)   
[2015년 06월 13일 후기](https://github.com/iamroot11B/linux_stable_3_14_4/wiki/15.06.13-study-%ED%9B%84%EA%B8%B0)   
[2015년 05월 30일 후기](https://github.com/iamroot11B/linux_stable_3_14_4/wiki/15.05.30-study-%ED%9B%84%EA%B8%B0)  
[2015년 05월 23일 후기](https://github.com/iamroot11B/linux_stable_3_14_4/wiki/15.05.23-study-%ED%9B%84%EA%B8%B0)  
[2015년 04월 04일 후기](https://github.com/iamroot11B/linux_stable_3_14_4/wiki/15-04-04-%ED%9B%84%EA%B8%B0)  
[2015년 04월 04일 후기](https://github.com/iamroot11B/linux_stable_3_14_4/wiki/15.06.13-study-%ED%9B%84%EA%B8%B0)<br>
[2016년 04월 30일 후기](https://github.com/iamroot11B/linux_stable_3_14_4/wiki/2016-04-30-%ED%9B%84%EA%B8%B0)

  
## 정리

>[Kernel Structure](https://github.com/iamroot11B/linux_stable_3_14_4/wiki/Linux-Kernel-Structure)   

>커널 소스 분석   
>[compressed/head.S](https://github.com/iamroot11B/linux_stable_3_14_4/wiki/compressed-head.S#compressedheads)   
>[kernel/head.S](https://github.com/iamroot11B/linux_stable_3_14_4/wiki/kernel-head.S#kernelheads)   
>[Start Kernel](https://github.com/iamroot11B/linux_stable_3_14_4/wiki/start_kernel-%ED%9D%90%EB%A6%84)
>>[lockdep_init]()   
>>smp_setup_processor_id   
>>debug_object_early_init   
>>boot_init_stack_canary   
>>cgroup_init_early   
>>```c
>>local_irq_disabled = true;   
>>```
>>boot_cpu_init   
>>page_address_init     
>>[arch_setup]()   
>>>[paging_init](https://github.com/iamroot11B/linux_stable_3_14_4/wiki/paging_init-%EC%A0%95%EB%A6%AC)   

##스터디 공부 자료
>[dts 설명](http://blog.dasomoli.org/508)   

##기타 정보

[코드분석용 vim plugin 설치](http://www.iamroot.org/xe/Lecture/173195)   
[vim plugin git](https://github.com/ygpark/vimconfig.git)  
[Vexpress 이미지 빌드 및 QEMU 부팅](https://github.com/iamroot11B/linux_stable_3_14_4/wiki/QEMU(vexpress-a9)-%EC%9D%B4%EB%AF%B8%EC%A7%80-%EB%B9%8C%EB%93%9C-%EB%B0%8F-booting-%EB%B0%A9%EB%B2%95)

###책   
[Linux Device Driver 책](https://lwn.net/Kernel/LDD3/)

###스터디 참조
[조만석 씨 (iamroot OB) GitHub - ARM10C](https://github.com/hephaex)