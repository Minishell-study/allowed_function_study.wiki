https://butter-shower.tistory.com/32?category=715664

http://pureguy.egloos.com/208049/

https://sunrinjuntae.tistory.com/123

-----

ioctl : in/out control 의 줄임말

int ioctl(int fd, int cmd, ...);

open 한 device 에 write() 나 read() 외에 다른 명령을 수행해야할 때 이 함수를 사용한다.

어떠한 device 를 open 하여 그 값을 fd 에 받고, 해당 device 에서 cmd 를 수행할 수 있도록 해준다.

cmd 수행할 때 필요한 인자가 있다면 뒤에 원하는대로 붙일 수 있다.

cmd 가 들어갈 인자에 sys/ioctl.h 에 있는 매크로값을 넣어 헤더에 선언된 명령을 수행하는 것도 가능하다.


-----


sys/ioctl.h


