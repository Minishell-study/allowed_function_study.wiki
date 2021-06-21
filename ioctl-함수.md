https://butter-shower.tistory.com/32?category=715664

http://pureguy.egloos.com/208049/

https://sunrinjuntae.tistory.com/123

https://mintnlatte.tistory.com/22

https://m.blog.naver.com/PostView.naver?isHttpsRedirect=true&blogId=yyg1368&logNo=60121772669

-----

ioctl : in/out control 의 줄임말

int ioctl(int fd, int cmd, ...);

open 한 device 에 write() 나 read() 외에 다른 명령을 수행해야할 때 이 함수를 사용한다.

어떠한 device 를 open 하여 그 값을 fd 에 받고, 해당 device 에서 cmd 를 수행할 수 있도록 해준다.

cmd 수행할 때 필요한 인자가 있다면 뒤에 원하는대로 붙일 수 있다.

cmd 가 들어갈 인자에 sys/ioctl.h 에 있는 매크로값을 넣어 헤더에 선언된 명령을 수행하는 것도 가능하다.

-----
device 를 여는게 뭐지????

/dev/ 폴더에 보니 pty... / tty... 파일들이 많이 있다.

pty / tty 파일은 또 뭐지 ??????

tty : TeleTYpe device (like terminal)

pty : Pseudo-teleTYpe device (like terminal)

우리에게 허용된 함수에 isatty, ttyname, ttyslot 이 있는 것으로 보아 tty device 를 이용하는 것 같다.



-----


sys/ioctl.h 매크로 함수

  - cmd 명령을 만드는 매크로 함수

   * _IO : 부가적인 데이터가 없는 명령을 만드는 매크로

   * _IOR : 디바이스 드라이버에서 데이터를 읽어오기 위한 명령을 만드는 매크로

   * _IOW : 디바이스 드라이버에 데이터를 써넣기 위한 명령을 만드는 매크로

   * _IOWR : 디바이스 드라이버에 읽고 쓰기를 위한 명령을 만드는 매크로

  - 사용 형식

   * _IO (매직번호, 구분번호)

   * _IOR (매직번호, 구분번호, 변수형)

   * _IOW (매직번호, 구분번호, 변수형)

   * _IOWR (매직번호, 구분번호, 변수형)

  - cmd명령을 해석하는 매크로 함수

   * _IOC_NR : 구분 번호 필드값을 읽는 매크로

   * _IOC_TYPE : 매직 번호 필드값을 읽는 매크로

   * _IOC_SIZE : 데이터의 크기 필드값을 읽는 매크로

   * _IOC_DIR : 읽기와 쓰기 속성 필드값을 읽는 매크로

