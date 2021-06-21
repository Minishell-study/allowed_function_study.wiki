int isatty(int fd);

The isatty() function tests whether fd is an open file descriptor referring to a terminal.

isatty() returns 1 if fd is an open file descriptor referring to a terminal; otherwise 0 is returned, and errno is set to indicate the error.

isatty : (is_a_tty) 인자로 보낸 fd 가 터미널을 open 한 것이 맞는지 확인한다.

맞으면 1 리턴, 아니면 0 리턴하면서 errno 에 어떤 에러가 발생했는지 보내준다.

-----
errno 체크

EBADF : fd is not a valid file descriptor.

fd 를 확인한 결과 허용값(사용중인 값)이 아닌 경우 return 0 하면서 errno 로 EBADF 를 보낸다.

ENOTTY : fd refers to a file other than a terminal.  

fd 를 확인한 결과 tty 가 아닌 다른 파일인 경우 return 0 하면서 errno 로 ENOTTY 를 보낸다.

On some older kernels, some types of files resulted in the error EINVAL in this case.

(which is a violation of POSIX, which specifies the error ENOTTY)

어떤 커널에서는 fd 가 터미널이 아닌 다른 어떤 타입의 파일인 경우 errno 로 EINVAL 을 보내기도 한다.


-----

char *ttyname(int fd);

: return name of a terminal

The function ttyname() returns a pointer to the null-terminated pathname of the terminal device that is open on the file descriptor fd, or NULL on error (for example, if fd is not connected to a terminal).  The return value may point to static data, possibly overwritten by the next call.

인자로 보내준 fd 가 tty 터미널 디바이스를 오픈한 경우에는 해당 터미널의 이름을 char * 타입으로 반환해준다. 해당 반환값은 널처리되어있다.

인자로 보낸 fd 가 터미널에 연결된 것이 아니거나 에러가 발생한 경우 NULL을 반환한다. 

받아온 포인터는 static data 라서 값이 바뀔 수 있다.

-----

int ttyslot(void);

ttyslot - find the slot of the current user's terminal in some file

The legacy function ttyslot() returns the index of the current user's entry in some file.




