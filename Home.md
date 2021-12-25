아래의 테스트케이스들은 평가 기준으로 삼은 클러스터 맥 bash 3.2 에서의 수행 결과를 기록한 것입니다.

### 따옴표처리, 환경변수 확장
입력: echo aa  
입력: e'ch'o aa  
입력: e"ch"o aa  
출력: aa  

입력: e"cho " aa  
출력: "echo : command not found" 출력. 종료코드 127  

입력: "echo aa"  
입력: "echo "aa  
출력: "echo aa: command not found"출력. 종료코드 127  

입력: echo aa"bb"  
입력: echo aa'bb'  
출력: aabb  

입력: echo a"aa  
입력: echo a'aa  
출력: 멀티라인 입력 --- 미구현, syntax error 처리  

입력: echo aa"bb'cc'dd"ee  
출력: aabb'cc'ddee  

입력: echo aa'bb"cc"dd'ee  
출력: aabb"cc"ddee  

입력: echo aa'bb"cc'dd"ee  
입력: echo aa"bb'cc"dd'ee  
출력: 멀티라인 입력 --- 미구현, syntax error 처리  

입력: echo $HOME  
출력: /Users/kanlee  

입력: echo p$HOME  
출력: p/Users/kanlee  

입력: echo $HOMEp  
출력: 빈 라인 출력  

입력: echo $USER$HOME  
출력: kanlee/Users/kanlee  

입력: echo $USER         $HOME  
출력: kanlee /Users/kanlee  

입력: echo '$HOME'  
출력: $HOME  

입력: echo "$HOME"  
출력: /Users/kanlee  

입력: echo a"$HOME"z  
출력: a/Users/kanleez  

입력: echo "a$HOME"z  
출력: a/Users/kanleez  

입력: echo $"HOME"  
출력: HOME  

입력: echo $'HOME'  
출력: HOME  

입력: echo $"$HOME"  
출력: /Users/kanlee  

입력: echo $  
출력: $  

입력: echo $=  
출력: $=  

입력: echo $+  
출력: $+  

입력: echo $$, $-, $#, $! 등등  
출력: 지정된 값 출력 --- 미구현. 그대로 출력하도록 처리  

입력: echo "aa $HOME '$USER' cc"  
출력: aa /Uers/kanlee 'kanlee' cc  

입력: echo 'aa $HOME "$USER" cc'  
출력: aa $HOME "$USER" cc  



### PATH, 절대경로, 상대경로의 파일 실행  

입력: ls  
출력 ls결과  

입력: ls -al  
출력: ls -al 결과  

입력: /bin/ls  
출력: ls 결과  

입력: /.   /..   ./   ../   ./.   ./..   ../.   ../..   //./   ./libft   libft/   .//////libft///  
출력: "is a directory"출력. 종료코드 126  

입력: libft/libft.h   ./main.c  
출력: "Permission denied"출력. 종료코드 126  

입력: libft/aaa   ./aaa  
출력: "No such file or.."출력. 종료코드 127  

입력: libft   main.c   aaa   ..  
출력: "command not found" 출력. 종료코드 127  

입력: .  
출력: 빌트인 dot command --- 미구현:  ..과 동일하게 처리)  


### 리디렉션

입력: ls -al > outfile  
출력: 결과를 outfile에 저장. 화면에는 아무것도 출력되지 않음  
     (outfile이 디렉토리인경우) "Is a directory" 출력. 종료코드 1  
     (outfile이 쓰기권한없는 파일인경우) "Permission denied" 출력. 종료코드 1  

입력: ls > outfile -al  
입력: > outfile ls -al  
출력: 위와 동일  

입력: tail -n 3 < infile  
출력: (infile이 존재하는 경우) infile의 마지막 세 줄을 화면에 출력  
    (infile이 존재하지 않는 경우) "No such file or.." 출력하고 종료코드 1  
    (infile이 디렉토리인 경우) tail이 에러를 출력하고 종료코드 1  
    (infile이 읽기권한없는파일인경우) "Permission denied" 출력하고 종료코드 1  

입력: tail -n < infile 3  
입력: tail < infile -n 3  
입력: < infile tail -n 3  
출력: 모두 위와 동일  

입력:  
cat >  
cat >>  
cat <  
cat <<  
cat > > a  
cat > < a  
cat > >> a  
cat >>> a  등등: syntax error. 종료코드 258  
cat <<< a :  here-string 리디렉션 --- 미구현. syntax error 처리  


### 중복 리디렉션

입력: echo aa > out1 > out2 > out3  
출력: 빈 파일 out1, out2 생성. out3에 aa 저장 (out1, out2가 기존에 있다면 내용 지워짐)  
     (out1, out3이 존재x, out2는디렉토리인경우) 빈파일 out1 생성, "Is a directory" 출력, out3는 생성되지 않음. 종료코드 1  

입력: echo aa > out1 >> out2 > out3  
출력: 빈 파일 out1 생성. out2의 내용은 변하지 않음(없다면 빈 파일생성). out3에 aa 저장  

입력: cat < in1 < in2 < in3  
출력: (in1, in2가 읽기권한이 있는 파일 또는 디렉토리, in3가 읽기권한이 있는 파일이라면) in3의 내용 출력  


### 인아웃 복합 리디렉션  

입력: cat < infile > outfile  
출력: (infile이 존재하는경우) infile의 내용을 outfile에 저장. 화면에는 아무것도 출력되지 않음.  
    (infile이 존재하지 않는경우) "No such file or.."출력. outfile 생성되지 않음. 종료코드 1  

입력: cat > outfile < infile  
출력: (infile이 존재하는 경우) 위와 동일  
     (infile이 존재하지 않는 경우) "No such file or.."출력. 빈 outfile 생성. 종료코드 1  

입력: cat < outfile > outfile  
출력: (outfile이 존재하는 경우) outfile의 내용 지워짐. 화면에는 아무것도 출력되지 않음.  
    (outfile이 존재하지 않는경우) "No such file or.."출력. outfile은 생성되지 않음. 종료코드 1  

입력: cat > outfile < outfile  
출력: 빈 파일 outfile 생성. 화면에는 아무것도 출력되지 않음.  

입력: cat < outfile >> outfile  
출력: (outfile이 존재하는데 빈파일인경우) 아무것도 출력되지 않음.  
    (outfile이 존재하지 않는경우) "No such file or.."출력. outfile은 생성되지 않음. 종료코드 1  
    (outfile이 존재하고 내용이 있는 경우) 무시무시한 일 (GNU cat 8.28은 input file is output file 출력)  

입력: cat >> outfile < outfile  
출력: (outfile이 존재하는데 빈파일인경우) 아무것도 출력되지 않음.  
    (outfile이 존재하지 않는경우) 빈 파일 outfile 생성. 화면에는 아무것도 출력되지 않음.  
    (outfile이 존재하고 내용이 있는 경우) 무시무시한 일 (GNU cat 8.28은 input file is output file 출력)  

입력: cat > outfile | cat < outfile  
출력: (bash 4.4 outfile 없을 때)  오류메시지 출력 후 stdin을 outfile에 저장. 종료코드 1  
      (bash 3.2 outfile 없을 때) 오류없이 stdin을 outfile에 저장. 종료코드 0  

입력: cat > outfile < outfile | cat < outfile  
출력: (bash 4.4 outfile 없을때) 오류메시지 출력, 빈 outfile 생성. 종료코드 1  
     (bash 3.2 outfile 없을 때) 오류없이 빈 outfile 생성. 종료코드 0  


### heredoc 리디렉션

입력: cat << EEE > outfile  
입력: cat > outfile << EEE  
출력: stdin에서 EEE가 입력될 때까지(또는 ctrl-D까지) 입력을 받음. 입력이 끝날 때까지 cat은 실행되지 않은 상태, outfile은 생성되거나 변경되지 않은 상태.
     ctrl-D 입력되면 현재 라인에, EEE 입력되면 다음 라인에 프롬프트 출력. 입력한 내용은 outfile에 저장.  
     outfile이 디렉토리거나 쓰기권한이 없어도 입력이 완료될 때까지 에러메시지 출력되지 않음  
     입력 도중 ctrl-c 누르면 입력을 중단하고 다음 라인에 프롬프트 출력. 종료코드1. outfile은 변화없음  
     입력 도중 ctrl-\ 누르면 아무 변화 없음.  


### 파이프

입력: cat | tail -n 3 | sort  
출력: stdin으로 받은 입력 중 마지막 세 줄을 정렬하여 stdout에 출력  

입력: echo aa | cat  
출력: 화면에 aa 출력  

입력: echo aa > outfile | cat  
출력: outfile에 aa 저장. 화면에 아무것도 출력하지 않음  

입력: cat | echo aa  
출력: 화면에 aa 출력. cat은 단 한줄의 입력만 받음.  

입력: cat | < nonexist  
출력: "No such file or.." 출력. cat은 단 한줄의 입력만 받음. 종료코드 1  

입력: cat > outfile | <nonexist  
출력: "No such file or.." 출력. cat은 EOF까지 입력을 받고 outfile에 저장. 종료코드 1  

입력: cat > outfile | <exist  
출력: cat은 EOF까지 입력을 받고 outfile에 저장. 종료코드 0  

입력: cat > outfile | echo aa  
출력: 화면에 aa 출력. cat은 EOF까지 입력을 받고 outfile에 저장.  

입력: cat < infile | cat > outfile  
출력: (infile이 읽기권한있는 파일인경우) infile의 내용을 outfile에 저장  
     (infile이 존재하지 않는 경우) "No such file or.." 출력, 빈파일 outfile 생성(기존에 내용이 있다면 지워짐). 종료코드 0  
     (infile이 디렉토리인 경우)  cat이 에러출력, 빈파일 outfile 생성(기존에 내용이 있다면 지워짐). 종료코드 0  

입력: cat > outfile | cat < infile  
출력: (infile이 읽기권한있는 파일인경우) infile의 내용 출력, stdin을 outfile에 저장. 종료코드 0  
     (infile이 존재하지 않는 경우) "No such file or.." 출력, stdin을 outfile에 저장. 종료코드 1  
     (infile이 디렉토리인 경우)  cat이 에러출력, stdin을 outfile에 저장. 종료코드 1  


입력: | echo aa  
출력: syntax error. 종료코드 258  

입력: echo aa |  
출력: 멀티라인 입력 --- 미구현, syntax error 처리  

입력: echo aa |  | echo bb  
출력: syntax error. 종료코드 258  

입력: echo aa || echo bb  
출력: 화면에 aa출력 --- 미구현 연산자  

입력: echo aa | >outfile | echo bb  
출력: 빈파일 outfile 생성, 화면에 bb 출력  

입력: cat > outfile < infile | cat < infile  
출력:   
(infile 존재) infile 내용 출력. infile의 내용을 outfile에 저장. 종료코드 0  
(infile 존재x) "No such file or.." 두번출력. 빈파일 outfile생성(기존에 내용이 있다면 지워짐). 종료코드 1  
(infile 디렉토리) cat이 두번 에러출력. 빈파일 outfile 생성(기존에 내용이 있다면 지워짐). 종료코드 1  

### 빌트인
입력: echo -n abc  
출력: abc바로 뒤에 프롬프트 출력.  

입력: cd main.c  
출력: "Not a directory" 출력. 종료코드 1  

입력: cd asdf  
출력: "No such file or.."출력. 종료코드 1  

입력: cd libft  
입력: cd libft aaaa  
입력: cd libft/../../minishell/././libft/.  
출력: libft로 이동  

입력: cd  
출력: $HOME으로 이동  

입력: unset HOME 한 뒤 cd  
출력: "HOME not set"출력. 종료코드 1  

입력: cd ~  
출력: $HOME으로 이동  

입력: pwd  
입력: pwd aaa  
출력: 현재경로 출력  

입력:  
export xx  
export yy=aa  
\-----
export는 xx와 yy 모두 출력, env는 xx출력안함  
echo $yy$xx$yy --- aaaa출력  
export yy --- yy에 변화 없음  

입력: export xx=a    b; echo $xx$xx  
출력: aa  

입력:  
export "ww=a     b"  
export xx"=a     b"  
export yy="a     b"  
export zz=a"     b"  
\-----  
env|sort 로 확인하면 ww=a     b로 동일  

입력: export xx="a          $USER     "    
\---  
export | grep xx 의 결과: declare -x xx="a          kanlee     "  
echo $xx$USER의 결과: a kanlee kanlee  

입력: unset  
입력: unset aaa  
출력: <nothing>  

입력: unset $HOME  
입력: unset /a  
출력: "unset: `arg`: not a valid identifier  

입력: unset PATH; ls  
출력: "No such file or.."출력.종료코드127  

입력:  
export PWD=a  
unset OLDPWD  
cd ..  
echo $OLDPWD --- a 출력  
export | grep OLDPWD --- 아무것도 출력되지 않음  
export OLDPWD  
export | grep OLDPWD --- a 출력  


입력: exit  
출력: "exit"출력. 쉘 종료하고 직전의 종료코드 리턴.  

입력: exit 3 5  
출력: "exit\nexit: too many arguments" 출력. exit 수행안함. 종료코드 1  

입력: exit a 5  
출력: "exit\nexit: a: numeric argument required"출력. exit 수행. 종료코드 255  

입력: exit 8  
출력: "exit"출력. exit 수행. 종료코드 8  

입력: exit -1  
출력: "exit"출력. exit 수행. 종료코드 255  

입력: exit 9223372036854775806  
출력: "exit"출력. exit 수행. 종료코드 254  

입력: exit 9223372036854775808  
출력: "exit\nexit: 922..: numeric argument required"출력. exit 수행. 종료코드 255  


### 빌트인 with 리디렉션

입력: cd .. > outfile  
출력: 현재디렉토리에 outfile 생성, 상위디렉토리로 이동  

입력: echo aa <nonexist  
출력: "no such file or.."출력. 종료코드 1  

입력: echo aa <exist
출력: aa 출력. 종료코드 0  


### 빌트인 with 파이프

입력: cd .. | echo aa  
출력: aa 출력. 경로이동없음  

입력: exit 9 | echo aa  
출력: aa 출력.   

입력: echo aa | exit 9  
출력: 아무것도 출력x, 종료코드 9  

입력: echo aa | exit 9a  
출력: exit: 9a: numeric argument required출력. 종료코드 255  

입력: export xx=yy | echo $xx  
출력: 빈라인 출력. $xx 저장되지않음  

입력: echo aa |<nonexist  
출력: "no such file or.."출력. 종료코드 1  

입력: echo aa |<exist  
출력: 아무것도 출력되지 않음. 종료코드 0  

입력: <nonexist | echo aa  
출력: "no such file or.."와 aa 출력. 종료코드 0  

입력: <exist | echo aa  
출력: aa 출력. 종료코드 0  


### 중첩 쉘
 매 bash 실행시마다 $SHLVL 1씩 증가  

입력:  
export xx  
export yy=zz  
bash  
export | grep xx --- 출력x  
export | grep yy --- declare -x yy="zz" 출력  


### 시그널처리
프롬프트에서  
Ctrl-C : 새 라인으로 프롬프트 출력. 종료코드 1  
Ctrl-D : 프롬프트 입력중엔 do nothing. 빈 프롬프트에서는 exit 출력하고 쉘 종료 (종료코드는 직전의 종료코드)  
Ctrl-\ : do nothing  

cat 실행 중에  
Ctrl-C : ^C 표시하고 작업 종료. 종료코드 130  
Ctrl-D : 작업 종료.  
Ctrl-Z : ^\Quit: 3  

