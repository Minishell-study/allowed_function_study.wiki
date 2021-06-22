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

-----
termios 구조체 중 c_cc 에 들어가는 속성 중 일부는 ctrl+C, ctrl+\ 등과 같은 제어문자에 대한 처리가 가능하도록 한다.

SIGINT 를 보내주도록 하는 속성에 대해서는 signal / kill  함수와 함께 연계해서 사용 가능 할 듯.

[signal, kill 위키 페이지](https://github.com/Minishell-study/allowed_function_study/wiki/signal,-kill)

The c_cc array defines the terminal special characters.
The symbolic indices (initial values) and meaning are:

VDISCARD

>(not in POSIX; not supported under Linux; 017, SI, Ctrl-O)

>Toggle: start/stop discarding pending output.  Recognized

>when IEXTEN is set, and then not passed as input.



VDSUSP

> (not in POSIX; not supported under Linux; 031, EM, Ctrl-Y)

> Delayed suspend character (DSUSP): **send SIGTSTP signal** 

> when the character is read by the user program.

> Recognized when IEXTEN and ISIG are set, and the system

> supports job control, and then not passed as input.



VEOF

> (004, EOT, **Ctrl-D**) End-of-file character (EOF).

> More precisely: 

> this character causes the pending tty buffer to

> be sent to the waiting user program without waiting for end-of-line.

> If it is the first character of the line, the read(2) in the user program returns 0, 

> which signifies end-of-file.

> Recognized when ICANON is set, and then not passed as input.



VEOL

> (0, NUL) Additional end-of-line character (EOL).

> Recognized when ICANON is set.



VEOL2

> (not in POSIX; 0, NUL) Yet another end-of-line character(EOL2).

> Recognized when ICANON is set.



VERASE

> (0177, DEL, rubout, or 010, BS, Ctrl-H, or also #) Erase character (ERASE).

> This erases the previous not-yet-erased character, 

> but does not erase past EOF or beginning-of-line.

> Recognized when ICANON is set, and then not passed as input.



VINTR

> (003, ETX, **Ctrl-C**, or also 0177, DEL, rubout)

> Interrupt character (INTR). **Send a SIGINT signal.**

> Recognized when ISIG is set, and then not passed as input.



VKILL

> (025, NAK, Ctrl-U, or Ctrl-X, or also @)

> Kill character(KILL).

> This erases the input since the last EOF or beginning-of-line.

> Recognized when ICANON is set, and then not passed as input.



VLNEXT

> (not in POSIX; 026, SYN, Ctrl-V) Literal next (LNEXT).

> Quotes the next input character, depriving it of a possible special meaning.

> Recognized when IEXTEN is set, and then not passed as input.



VMIN

> Minimum number of characters for noncanonical read (MIN).



VQUIT

> (034, FS, **Ctrl-\\**)

> Quit character (QUIT).  **Send SIGQUIT signal.**

> Recognized when ISIG is set, and then not passed as input.



VREPRINT

> (not in POSIX; 022, DC2, Ctrl-R)

> Reprint unread characters(REPRINT).

> Recognized when ICANON and IEXTEN are set, and then not passed as input.



VSTART

> (021, DC1, Ctrl-Q)

> Start character (START).  Restarts output stopped by the Stop character.

> Recognized when IXON is set, and then not passed as input.



VSTATUS

> (not in POSIX; not supported under Linux; status request: 024, DC4, Ctrl-T).

> Status character (STATUS).  Display status information at terminal,

> including state of foreground process and amount of CPU time it has consumed.

> Also sends a SIGINFO signal (not supported on Linux) to the foreground process group.



VSTOP

> (023, DC3, Ctrl-S)

> Stop character (STOP).  Stop output until Start character typed.

> Recognized when IXON is set, and then not passed as input.



VSUSP

> (032, SUB, **Ctrl-Z**) Suspend character (SUSP).

> **Send SIGTSTP signal.**

> Recognized when ISIG is set, and then not passed as input.



VSWTCH

> (not in POSIX; not supported under Linux; 0, NUL)

> Switch character (SWTCH).  Used in System V to switch shells in shell layers, 

> a predecessor to shell job control.



VTIME

> Timeout in deciseconds for noncanonical read (TIME).



VWERASE

> (not in POSIX; 027, ETB, Ctrl-W) Word erase (WERASE).

> Recognized when ICANON and IEXTEN are set, and then not passed as input.

--

An individual terminal special character can be disabled 

by setting the value of the corresponding c_cc element to _POSIX_VDISABLE.

--

The above symbolic subscript values are all different, 

except that VTIME, VMIN may have the same value as VEOL, VEOF, respectively.

In noncanonical mode the special character meaning is replaced by the timeout meaning.

For an explanation of VMIN and VTIME, see the description of noncanonical mode below.


