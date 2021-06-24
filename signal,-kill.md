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


