# signal

void signal(int sig, (void *)func);

cub3D에서 mlx_hook 돌릴 때 미리 함수 돌려놓고 키 값 들어오는것 대기하는 것 처럼 

ctrl+# 를 기다리면서 main 을 수행하다가 ctrl+# 이 들어오면 그 때 signal 이 작동하면서 sig 가 들어오고, 

이 sig 라는 int 값을 지정해준 func 에 인자로 보내면서 func이 수행된다.

우리 과제에서 signal 수행 가능한 sig 값은 ctrl + C , ctrl + \\ 가 들어왔을 때 이다.

-----
# sig 매크로 값

ctrl + C : SIGINT(헤더에 매크로로 지정되어있음)

ctrl + \\ : SIGQUIT

------
시그널이 들어오면 signal() 함수를 이용해 개발자가 해당 시그널에 대한 action 을 바꿀 수 있다.

시그널은 하나의 프로세스에 하나의 시그널이 할당되므로 멀티쓰레드를 사용하는 경우에 모든 스레드에 하나의 시그널을 받게된다.

fork 함수를 이용해 자식 프로세스를 만드는 경우 부모 프로세스의 시그널을 복제해간다.

execve 를 수행할 때에는 시그널에 대한 처리가 기본값으로 변경된다. 

>>

- A process can change the disposition of a signal using sigaction(2) or signal(2).

(The latter is less portable when establishing a signal handler; see signal(2) for details.)

- Using these system calls, a process can elect one of the following behaviors 

to occur on delivery of the signal: perform the default action; ignore the signal;

or catch the signal with a signal handler, a programmer-defined function 

that is automatically invoked when the signal is delivered.

- By default, a signal handler is invoked on the normal process stack.

It is possible to arrange that the signal handler uses an alternate stack; see sigaltstack(2) 

for a discussion of how to do this and when it might be useful.

- The signal disposition is a per-process attribute: in a multithreaded application, 

the disposition of a particular signal is the same for all threads.

- A child created via fork(2) inherits a copy of its parent's signal dispositions.

During an execve(2), the dispositions of handled signals are reset to the default; 

the dispositions of ignored signals are left unchanged.

-----

# kill

int kill(pid_t pid, int sig);

특정 sig 정보를 특정 pid 로 보내주는 역할

<< 아래 내용을 실제 함수 써보면서 어떻게 돌아가는건지 체크해봐야할듯. >>

If pid is positive, then signal sig is sent to the process with the ID specified by pid. 
특정 프로세스에 보냄

If pid equals 0, then sig is sent to every process in the process group of the calling process. 
모든 형제들에게 공유?

If pid equals -1, then sig is sent to every process for which the calling process has permission to send signals, except for process 1 (init), but see below. 
pid = 1 인 프로세스(초기 프로세스)를 제외하고  모든 프로세스에 공유한다.?

If pid is less than -1, then sig is sent to every process in the process group whose ID is -pid. 
pid = -pid 인 프로세스에 있는 모든 프로세스에 공유한다.?

If sig is 0, then no signal is sent, but existence and permission checks are still performed; this can be used to check for the existence of a process ID or process group ID that the caller is permitted to signal.


