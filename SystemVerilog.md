
#  [Verification method]
>## BMP file format
>-  SystemVerilog의 파일 입출력 기능을 활용하면, 소프트웨어처럼 **중간 결과를 파일로 덤프하고 분석** 하는 게 가능
>- 이 개념을 통해 어떤 데이터든 헤더랑 데이터를 분리해서 내가 원하는 데이터만 갖고 검증 할 수 있다는 것을 깨달음
>- 1.분리: 헤더 제거 → 순수 데이터 /   2.처리: 내 로직으로 변환/검증 /   3.재구성: 헤더 추가 → 표준 포맷으로 저장
>- ex) image_data verfication / image.bmp



# [coding_skill]

## odd / even 
> line buffer

✔️ 결론: return 값을 받으려고 선언한 변수다.

read() 함수를 사용하기 위해 반드시 선언해야 하는 “필수 변수”는 아니고,
return 값(=읽은 바이트 수)을 저장하고 싶을 때만 쓰는 선택 변수야.







# [code_grammar]

## function 
> "지연 없이 바로 결과 내는 연산용” / call 즉시 return 
### structure
function [return_type] function_name (input 타입 변수명, ...); <br/>
       // 실행 구문<br/>
    return 값;<br/>
endfunction<br/>

## task
> “시간 흐름이 필요한 동작용”

