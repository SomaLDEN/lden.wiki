#Linux Dynamic Event Notifier 개발을 위한 코딩 컨벤션 정리 (C언어)

## 1. Map 이름

map을 하나만 사용하는 경우, `분야명_이벤트명_map` 으로 정의한다. 예를 들어 **task.create**에 쓰이는 맵을 만든다면:

	BPF_HASH(task_create_map, u32, u64);
	
와 같이 선언한다.
map을 여러개 사용하는 경우, `분야명_이벤트명_map_맵의 특징` 으로 정의한다.

	BPF_HASH(task_create_map_tid, u32, u64);
	BPF_array("array", u32, u64, task_create_map_total, NUM_TOTAL_MAP_SIZE);

## 2. 함수 이름

`분야명_이벤트명_함수호출지점`으로 정의한다. 예를 들어 **task.exit**에 쓰이는 함수를 작성한다면,

#### 1. 시작하는 지점에 호출할 경우

	int task_exit_begin(struct pt_regs *ctx, ...)
	
#### 2. 끝나는 지점에 호출할 경우

	int task_exit_end(sturct pt_regs *ctx, ...)

와 같이 선언한다.

## 3. 몇 가지 변수 이름

####1. map의 value가 되는 구조체

value를 구성하는 변수의 종류에 **관계 없이** 구조체로 감싸기로 한다. 해당 구조체의 이름은 `분야명_이벤트명_value`으로 정의한다. 예를 들어, **memory.alloc**에 쓰이는 변수 구조체를 정의한다면,

	struct memory_alloc_value
	{
		u64 count;
		u64 size;
	}

와 같이 한다. 만약 **memory.free**처럼 count만을 측정한다고 하면,

	struct memory_free_value
	{
		u64 count;
	}

와 같이 선언한다. 이는 python 부에서 해당 value를 호출할 때, `v.count` 나 `v. value`와 같은 혼돈을 최소한으로 줄이기 위함이다.

#### 2. 기타 변수

되도록 무엇에 대한 변수인지 이름을 명확하게 한다.

## 4. 상수 선언

상수를 코드 중간에 절대 삽입하지 않고 코드 상단에 반드시 `#define` 으로 정의한다. 상수명은 어떤 의미의 상수인지 명확하게 대문자와 \_(언더바)로 구성되게 하며 제일 앞에 `NUM_`을 붙여준다. 예를 들어, 작년의 연도를 상수로 정의하고자 할 때 아래와 같이 정의할 수 있다:

	#define NUM_LAST_YEAR 2014

## 5. 기타 문단 구성

#### 1. 주석

- `//comment`나 ``/*comment*/``은 작성자의 재량으로 한다.

#### 2. 중괄호와 탭 처리

- 중괄호를 열거나 닫는 경우, 바로 이전 문장에서 한 번 개행 후 탭 없이 쓰고 바로 개행한다.
- 스코프로 묶인 문장들은 해당 스코프를 감싸는 중괄호로부터 탭 한 번의 간격을 유지한다.
- 조건문이나 반복문의 경우, 안의 문장이 한 줄이라면 중괄호를 사용하지 않는다.

예시는 아래와 같다:

	if (example1)
	{
		example;
		example;
		example;
	}
	
	for (example2; example3; example4)
		example;

#### 4. 소괄호 처리

- 다양한 연산이 중첩되어 있는 조건문 혹은 계산문의 경우, 연산자의 우선순위에 의해 제대로 실행되더라도 소괄호를 씌워 관계를 명확하게 한다.

틀린 예시는 아래와 같다:

	if (3 + 5 < 8 + 3 * 7 && func(example))
	{
		...
	}

위의 예시는 아래와 같이 수정된다:

	if (((3 + 5) < (8 + (3 * 7))) && func(example))
	{
		...
	}

#### 5. 개행

- 일반적인 개행 혹은 함수 프로토타입 나열, 조건문 작성 시 한 줄이 길어져 시행하는 개행은 작성자의 자유로 하되, 모든 코드에서 두 줄 이상의 공백이 생기지 않게 한다.