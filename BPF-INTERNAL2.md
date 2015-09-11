#BPF INTERNALS - 1
네트워크 패킷 분석은 많은 종류의 기술이 요구되었다.
네트워크 패킷이 하드웨어(데이터 링크 레이어) 도달하여 시스템에서 쓸만하게 브라우져에서 보도록 도달하는 순간?
연결시스템이 발전되고 있는 데이터 전송량이 엄청나다. 그리고 네트워크 분석을 위한 지원 기반시설(infrastructure)은 필요하였다 패킷을 빠르게 필터링하기위해.
패킷 필터링의 첫 개발 콘셉은 


BSD Packet Filters는 CFG기반으니 필터 디자인이다 
트리를 쓰는데신 CFG 를 기반으로 디자인 하였다. 
오른쪽은 false 왼쪽은 true
![그림](https://suchakra.files.wordpress.com/2015/05/cfg.png)

이 evaluation은 미리 결정이된다.


##the BPF Machine


#BPF INTERNALS 2
최근에 일어난 BPF의 변화들이 어떻게 매우 안정화되고 커널vm에 적용되었는지 그리고 그 다음 개선점(next big thing)에 관해 이야기한다.이글에서는 단순히 필터링이 아니라 그 너머에 관해 이야기 한다..

BPF의 가장 매력적인 특징은 개발자에게 주는 접근(access)이다. 개발자들은 동적으로 컴파일된 코드를 커널안에서 실행할수 있다. (제한된 context에서 그러나 안전한) 그거 자체로도 매우 가치가 있다.

이전에 봤듯이 BPF는 단순히 네트워크 패킷을 필터링 하는것 뿐만 아니라 **seccomp**, **tracing**,(샌드박싱(아마 어플별로 제한된 시스템콜과 공간을 제공하는거 같은데?)하고 추적??) 등등이다.
BPF의 예정된 수순(언젠간 일어날일?)의 시나리오는 발전하고 네트워크 필터링의 세상에서 나오는것이다. 
아키텍쳐와 bytecode를 발전시키기위해(개선) 많은 제안들이 추가되고 있다. 

##Architecture
classic BPF (우리가 전 포스트에서 다루었던 2개의 32비트 레지스터를 가지고 있는) A and X.
모든 Arithmetic operations(산술연산들)은 2개의 레지스터를 지원하고 동작한다. 
새로운 BPF인 eBPF는 64bit 레지스터를 지원하고 load/stores를 지원한다. 
이는 또한 새로운 명령어인 BPF\_CALL (새로운 kernel-side helper functions으로 쓰일수 있다.)담고있다.
eBPF는 x86\_64를 따른다. eBPF의 x86레지스터 맵핑이다.
```
R0 – rax      return value from function
R1 – rdi      1st argument
R2 – rsi      2nd argument
R3 – rdx      3rd argument
R4 – rcx      4th argument
R5 – r8       5th argument
R6 – rbx      callee saved
R7 - r13      callee saved
R8 - r14      callee saved
R9 - r15      callee saved
R10 – rbp     frame pointer

```
machine ABI 와 유사성처럼 불필요한 레지스터 유출이나 복사는 지향될 수 있다.
R0레지스터는 eBPF 프로그램에서 return을 저장하고 R1레지스터를 통해 eBPF프로그램의 contexts는 load될수 있다.
초기에는 오직 2개의 점프 타겟만 사용되었지만 (True나 False) Target 둘.
지금은 arbitary jump targets이 가능하다.(아마 여러군데 가능하다는 뜻인듯?) true나 fall through
또다른 eBPF instruction set에 요소는 in\_kernel JIT compiler사용의 쉬움이다. 
eBPF 레지스터 그리고 대부분의 instruction은 1 대 1 맵핑되어있다. 이건 결과물을 만든다 이런 ebpf instructions any external compier(in userspace)로부터 /곤란한 일이 아닌.
물론 어떤 executions전에 gnerated bytecode는 verifier를 통해 kenel에 들어갈지 온전함(sanity)? 체크된다.
verifier 그 안에는 매우 흥미롭고 중요한 코드들과 스토리가 있다.

##Building BPF Programs
유저의 시점에서 새로운 eBPF bytecode는 이제 또다른 골칫거리를 만들수 있다.
그러나 LLVM based backend 가 이제 instructions을(BPF pseudo-machine type) 직접 지원한다. 이것은
그래서 BPF는 2가지 파트가 될수 있다.(필터는 더이상 필수적이지 않다. )
- kernal part(the BPF bytecode which will get loaded in the kernel)
- userspace part(which may, if needed gater data from the kenerl part)


최근에는 eBPF프로그램을 특정할수 있다. 엄격한 C 같은 언어에서
```

#include <include/bpf.h>

int answer(struct bpf_context *ctx)
{
    int life;
    life = ctx->arg1;

    if (life == 42){
        return 1;
    }
    return 0;
}
```
C like syntax 는 BPF binary 를 만든다. 그런다음 이 BPF바이너리는 커널에서 load될수 있다.
그리고 BPF 'assembly' 예시 (LLVM backed)에 의해 생긴
```
       .text
        .globl  answer
        .align  8
answer:                                 # @answer
# BB#0:
        ldw     r1, 0(r1)
        mov     r0, 1
        mov     r2, 42
        jeq     r1, r2 goto .LBB0_2
# BB#1:
        mov     r0, 0
.LBB0_2:
        andi    r0, 1
        ret

```

어셈으로 직접 짤수도 있지만 가능하면 그냥 LLVM이용하느게 편합니다.
we can probably just use pt_regs as the context and get individual register values at each time the probe is hit.
 As of now, some helper functions are available in BPF as well, which can get the current timestamp. You can have a very cheap tracing tool right there
 
##BPF Maps
eBPF의 가장 흥미로운 특징중 하나는 BPF maps이다. 이는 abstract data type 처럼 보이고 처음에는 hash tabe 이였다. 그러나 커널 3.19 이후로 array maps를 지원함?
bpf\_maps는 eBPF 프로그램의 실행으로 부터 생긴 데이터를 저장할수 있다. 
arraymap.c, hashtab.c에서 구현을 볼수 있다. 
BPF syscall은  유저와 ePBF사이의 상호작용을위한 중요한 인터페이스다. 
이를 통해 BPF맵이 어떻게 동작하느지 알수 이싿.

###BPF Syscall
eBPF의 또다른 좋은점은 새로운 syscall이 추가되었고 이것은 BPF프로그램을 다루는것을 좀더 쉽게 만들어준다. 
example to load a BPF program you could call
```
syscall(__NR_bpf, BPF_PROG_LOAD, &attr, sizeof(attr));

```
물론 이것은  아래의 bpf\_attr structure를 미리 채워놓은건과 연관된다.
```
union bpf_attr attr = {
    .prog_type = prog_type, /* kprobe filter? socket filter? */  
    .insns = ptr_to_u64((void *) insns), /* complete bpf instructions */
    .insn_cnt = prog_len / sizeof(struct bpf_insn), /* how many? */
    .license = ptr_to_u64((void *) license), /* GPL maybe */
    .log_buf = ptr_to_u64(bpf_log_buf), /* log buffer */
    .log_size = LOG_BUF_SIZE,
    .log_level = 1,
};
```

물론 이건 좀 귀찮아보이지만 지금은 wrapper functions 가 in bpf\_load.c 와 libbpf.c에 배포되었고 사람들을 도와줄것이다. bpf프로그램의 많은 자세한 사항들을 직접 안주도록??(설정 간소화?)
BPF syscall에서는 지원되는 auguments들에 의해 발생하는 일(happen)들이 결정된다.
BPF프로그램이 어떻게 load되는지 보자면 샘플프로그램에서 만들어진 BPF bytecode를 가지고있다. 그리고 이제 우리는 load it up 하기를 원한다. 우리는 load\_bpf\_file() wrapper function의 도움을 받아 (BPF ELF file 을 parsing) 그리고 BPF bytecode를 relevant section으로부터 extracts한다.
그것은 물론 모든 ELF sections들을 iterate하다. 라이센스 정보, map info드듣을 얻기위해.
결국은 BPF프로그램의 type에 따라  - Kprobe/kretprobe or socket program, the info and bytecode는 ELF파싱으로부터 수집되어진다. bpf\_attr attribute structure 는 채워지고 actual syscall이 만들어진다.

###Creating and accessing BPF maps
arguments들에 의 생기는 많은 액션들이 있다. bpf/syscall.c를 보면 userspace side 로부터 new BPF syscall이 the rescue and allows most of these operations, bpf_maps 가 동작하도록
그러나 kernel side에서는 몇개의 특수한 helper funcion 그리고 BPF\_CALL instruction의 사용과 함께 
maps의 값은 업데이트되고 지워지고 accessed되어진다.
이러한 helpers드릉ㄴ 
These helpers inturn call the actual function according to the type of map – hash-map or an array. For example, here is a BPF program that just creates an array-map and does nothing else,

```
#include <uapi/linux/bpf.h>
#include "bpf_helpers.h"
#include <linux/version.h>

struct bpf_map_def SEC("maps") sample_map = { 
    .type = BPF_MAP_TYPE_ARRAY,
    .key_size = sizeof(u32),
    .value_size = sizeof(unsigned int),
    .max_entries = 1000,
};

char _license[] SEC("license") = "GPL";
u32 _version SEC("version") = LINUX_VERSION_CODE;
```

When loaded in the kernel, the array-map is created. Form the userspace we can then probably initialize the map with some values with a function that look likes this,

```
static void init_array() 
{
    int key;
    for (key = 0; key < 1000; key++) {
        bpf_update_elem(map_fd[0], &key, &value1, BPF_ANY);
    }
}
```

where bpf_update_elem() wrapper is in-turn calling the BPF syscall with proper arguments and attributes as,
```
syscall(__NR_bpf, BPF_MAP_UPDATE_ELEM, &attr, sizeof(attr));
```
이러한 inturn calls map_update_elem() -> 안전하게 key and value를 카피한다 copy\_from\_user()를 이용하여 그리고  calls the specialized function for updating the value for array-map at the specified index
 Similar things happen for reading/deleting/creating has or array maps from userspace.


So probably, things will start falling into pieces now from the earlier post by Brendan Gregg where he was updating a map from the BPF program (using the BPF CALL instruction which calls the internal kernel helpers) and then concurrently accessing it from userspace to generate a beautiful histogram (through the syscall I just mentioned above). BPF Maps are indeed a very powerful addition to the system. You can also checkout more detailed and complete examples now that you know what is going on. To summarize, this is how an example BPF program written in restricted C for kernel part and normal C for userspace part would run these days:

![eBPF-session](https://suchakra.files.wordpress.com/2015/08/ebpf-session.png)

In the next BPF post, I will discuss the eBPF  verifier in detail. This is the most crucial part of BPF and deserves detailed attention I think. There is also something cool happening these days on the Plumgrid side I think – the BPF Compiler Collection. There was a very interesting demo using such tools and the power of eBPF at the recent Red Hat Summit. I got BCC working and tried out some examples with probes – where I could easily compile and load BPF programs from my Python scripts! How cool is that :) Also, I have been digging through the LTTng’s interpreter lately so probably another post detailing how the BPF and LTTng’s interpreters work would be nice to know. That’s all for now. Run BPF.