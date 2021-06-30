-----
```
          |     부모 프로세스                 |      자식 프로세스
ctrl + C  |   새 프롬프트 띄우기               |    수행중인 명령 종료
ctrl + D  |  프롬프트에 exit 띄우고 프로그램 종료  |   stdin 작성중이라면 EOF 처리
ctrl + \  |   아무 일도 일어나지 않는다          | 수행중인 명령이 종료되고 ^\\Quit: 3 를 띄운 뒤 새 프롬프트 띄운다.

```
-----
# ctrl + C
cat 명령어처럼 stdin 대기 중에 ctrl+C 하면 작성중인 내용 무시하고 바로 명령어가 종료된다.

-> 명령 수행 대기중 : 자식 프로세스에서 signal 발생

명령어 실행중이 아닌 경우에는 \n 입력과 같은 역할을 한다

-> 프롬프트에 무엇인가 작성중(혹은 아무 것도 적지 않은 경우) : 부모 프로세스에서 signal 발생

-----
# ctrl + D
cat 명령어처럼 stdin 대기 중에 ctrl+D 하면 **그 때 까지 작성된 stdin 에 대해서 명령어 처리하고** 진행중인 명령이 종료된다.

-> 명령 수행 중 : 자식 프로세스에서 signal 발생

기본 대기 화면에서 ctrl + D 하면 exit 이 실행된다 (exit 출력)

-> 기본 대기 화면 : 부모 프로세스에서 signal 발생

-----
# ctrl + \\

명령어 실행 중 ctrl + \\ 을 입력하면 ctrl + C 와 유사하나 ^\\Quit: 3 을 출력하면서 명령이 종료된다

-> 명령 수행 중 : 자식 프로세스에서 signal 발생

명령어 실행 중이 아닌 경우에는 아무런 일도 일어나지 않는다.

-> 부모 프로세스에서 signal 발생

![test_image](https://github.com/Minishell-study/allowed_function_study/blob/master/test1.png)