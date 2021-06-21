tcgetattr (tc_get_attribute)

int tcgetattr(int fd, struct termios *termios_p);

The tcgetattr() function shall get the parameters associated with the terminal referred to by fildes(file descriptor) and store them in the termios structure referenced by termios_p. The fildes(file descriptor) argument is an open file descriptor associated with a terminal.

어떤 터미널에서 open 한 결과로 이용 중인 fd 를 tcgetattr 에 인자로 보내면, 해당 fd 를 통해 그 fd 가 열린 터미널의 정보를 가져올 수 있다.

이 때 가져오는 정보는 두번째 인자인 termios_p 라는 구조체에 저장된다.

-----

tcsetattr (TerminalControl_set_attribute)
 
int tcsetattr(int fd, int optional_actions,  const struct termios *termios_p);

The tcsetattr() function shall set the parameters associated with the terminal referred to by the open file descriptor fildes (an open file descriptor associated with a terminal) from the termios structure referenced by termios_p as follows:

어떤 터미널에서 open 한 결과로 이용 중인 fd 를 tcgetattr 에 인자로 보내면, 해당 fd 를 통해 그 fd 가 열린 터미널의 정보를 알 수 있다.

해당 터미널에 필요한 요소(parameters)들을 termios_p 구조체에 있는 내용으로 셋팅한다.

-> tcgetattr() 를 통해 termios_p 정보를 가져온 뒤 그 정보를 이용하면 새로운 터미널에서도 tcsetattr() 를 통해 tcgetattr() 를 수행한 터미널과 동일한 형태로 셋팅된 터미널을 열 수 있다. 

tcgetattr() 를 통해 정보를 가져온 뒤, 구조체 안의 속성을 변경하여 변경된 termios_p 를 이용해 tcsetattr() 하면 이 전의 터미널과 다른 셋팅의 새로운 터미널이 열린다.

터미널을 생성하는 시점은 optional_actions 에 넣어준 인자에 따라 결정된다.

-----

optional_actions

>TCSANOW : 속성을 바로 변경한다.

>TCSANOW : the change occurs immediately.

>TCSADRAIN : 송신을 완료한 후 변경한다.

>TCSADRAIN :   the change occurs after all output written to fd has been
              transmitted.  This option should be used when changing
              parameters that affect output.

>>터미널에서 fd(디바이스?) 에 output 해야하는 것이 있다면 모두 보낸 뒤 속성 변경한다.

>TCSAFLUSH : 송수신 완료 후 변경한다.

>TCSAFLUSH :   the change occurs after all output written to the object
              referred by fd has been transmitted, and all input that
              has been received but not read will be discarded before
              the change is made.

>>터미널에서 fd(디바이스?) 에 output 을 완료하고 받은 input 이 있다면 모두 받고 속성을 변경한다.
>>read 하지 않은 input 에 대해서는 속성 변경 전에 삭제한다.(무시하는걸까?)

------
struct termios 는 어떤거지????

termios : TERMinal In Out interfaces Structures

https://blog.naver.com/choi125496/130034222760

http://neosrtos.com/docs/posix_api/termios.html

```
struct termios
{
    tcflag_t c_iflag;    /* input flags */
    tcflag_t c_oflag;    /* output flags */
    tcflag_t c_cflag;    /* control flags */
    tcflag_t c_lflag;    /* local flags */
    cc_t     c_cc[NCCS]; /* control chars */
    speed_t  c_ispeed;   /* input speed */
    speed_t  c_ospeed;   /* output speed */
};
```