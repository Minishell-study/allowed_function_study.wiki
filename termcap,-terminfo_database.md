http://www.xevious7.com/linux/lpg_8.html

------
2021.06.23

미니쉘의 기본 형태를 따왔다고 생각했으나 그냥 모습만 배꼈을 뿐 기능은 전혀 맞지 않다.

히스토리 구현을 위해서는 "프롬프트이름 $ " 뒤에 오는 내용이 단순 stdout 으로 출력되거나 stdin 으로 쓰고있는 글자가 아닌 다른 형태로 출력되어야 할 것 같다.

(그래야 작성 중 위/아래 커서를 움직여도 다른 부분은 "프롬프트이름 $" 부분은 고정된 상태로 그 뒤 내용이 변경되어 보일 것 같다.)

이 부분을 해결하기 위해서는 termcap, terminfo_database 에 대한 이해가 먼저 되어야할 것 같다.

이를 이용하면 termcap 기능 중 Boolean Capabilities 에 있는 
* da	표시(display)가 화면 위로 유지된다.
* eo	공백이 커서 위치의 모든 문자들을 지운다.

등의 기능을 통해 히스토리를 만들 수 있을 것으로 기대되며 나아가 단순 이 과제를 해결하는 것에서 그치지 않고 단말기/터미널/디바이스 전반에 대한 이해가 향상될 것으로 생각된다.

파싱(받아온 입력값을 해석하여 맞는 명령을 실행)도 신경써야할 부분이 많고 까다롭다고 소문나있고,

히스토리(를 비롯한 전반적인 프롬프트?디바이스? 관리)와는 결이 달라 이 두 파트를 나누어 팀 내 역할 분배를 하면 어떨까 생각된다.

------
그런데!!!!!! new subject 에서 허용해주는 함수를 이용하면 터미널에 입력한 값을 바로바로 char * 로 바꿔주고 관리할 수 있다.

이 내용은 새로운 페이지에서 ...

[history 관련함수](https://github.com/Minishell-study/allowed_function_study/wiki/history-%EA%B4%80%EB%A6%AC-%ED%95%A8%EC%88%98-(readline,-rl_on_new_line,-rl_replace_line,-rl_redisplay,-add_history))