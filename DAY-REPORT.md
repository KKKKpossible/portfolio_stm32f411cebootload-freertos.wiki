# DAY 10 [23.03.20]
1. window form에서 wpf로 pc program framwork 변경 시도.  
https://www.youtube.com/watch?v=KfY6DqWtcqs&list=PLxU-iZCqT52Cmj47aKB1T-SxI33YL7rYS&index=4 에서 공부중

# DAY 9 [23.03.17]
1. PC program hex file parsing 추가 완료
2. pc program hex file에서 start address fetch하여 text box에 적용
3. hex file에서 checksum calculate 추가
4. hex file download 정상동작 확인

# DAY 8 [23.03.16](prototype done)
1. TAG 작성중 sector 4를 사용  
(64KB의 섹터를 사용중으로.. 추후에 EEPROM또는 external flash에 write예정)
2. TAG를 사용하기위해 Boot loader sector를 0 ~ 4에서 0 ~ 3으로 변경
3. Firmware sector는 5 ~ 7을 사용
4. firmware flash write, tag write구현
5. download 할 firmware의 vector table offset을 제대로 설정해주어 prototype을 완성하였다.

# DAY 7 [23.03.15]
1. file write 통신 확인완료
2. file load size display 추가
3. 통신프로토콜 변경 start_bit_0, start_bit_1, cmd, data_length, data..., checksum, stop_bit_0, stop_bit_1
4. data 부분에서 special char이 발생할시 data length가 변경되며 이로 인해서 checksum 계산을 처음부터 다시해야하는 문제가 있다.  
이를 수정하기위해 file writer를 dummy queue와 origin queue로 각각 enqueue하였다.  
dummy queue로 data length를 계산하고 이를 protocol에 write하였고  
origin queue로 data를 parse하여 transmit하였다.  
정상동작 확인
5. usb trasmit callback loop 추가
6. done time cost message box 추가

# DAY 6 [23.03.14]
1. PC monitor serial port close 버튼 추가, rx code 추가
2. firmware serial cmd act transmit 코드 추가
3. checksum calculate 구현중 file write 부분에서 문제 발생 해결중

# DAY 5 [23.03.13]
1. PC monitoring 프로그램 special char 처리
2. Firmware rx special char 처리

# DAY 4 [23.03.10]
1. Window form transfer 작업 프로토타입 완성
2. 펌웨어 comm 파일, parser파일, system state파일 작성완료

# DAY 3 [23.03.09]
1. BINARY FILE WRITE는 어려움없을것으로 보인다.
2. HEX 파일일 경우와 ELF파일일 경우.. 파일 프로토콜이 따로 있는것으로 보임  
https://ko.wikipedia.org/wiki/%EC%9D%B8%ED%85%94_HEX
3. parser, 통신 프로토콜 작성중
4. window gui 프로그램 작성중
5. usb cdc와 commbuff, parser 연결 및 구현

# DAY 2 [23.03.08]
1. https://www.youtube.com/watch?v=13R6SNkbdEA 에서 부트로더 생성 자료얻는중
2. 부트로더를 위해서 펌웨어를 만들때 변경해야하는 사항은 3가지이다.
3. 첫번쨰 링커스크립트 수정 그중 펌웨어 시작 위치를 변경해야한다.
4. 두번째 링커스크립트에서 플래시 사이즈를 변경해야한다.
5. 세번째 인터럽스 벡터 테이블 주소를 변경해야한다.
6. ﻿인터럽트 벡터테이블을 변경할 수 있는 SCB->VTOR은 system_stm32f4xx.c에 systemInit함수에 있다.  
VECT_TAB_OFFSET에 펌웨어 시작 주소가 변경된만큼 오프셋을 선언한다.
7. 펌웨어의 시작점에서 4바이트는 스택포인터가 들어있어서 점프는 이 스택포인터 이후로 점프해야한다고 한다.
8. 이 점프한 위치에는 펌웨어 시작 함수의 주소가 들어있다고 한다. 그래서 이 함수를 사용하려면 이중함수 포인터변수를 만들어서 이 주소를 리턴한다음 역참조해서 점프하는듯하다.
9. 점프하기전에 bspDeinit함수를 호출한뒤에 이중함수포인터를 역참조해서 호출한다.
10. bspDeinit이란 페리페럴을 모두 deinit함수를 호출한뒤에 인터럽트 ICR을 모두 0xFFFFFFFF으로 초기화한뒤 인터럽트들을 모두 끄고 시스틱타이머 카운트를 0으로 초기화하는작업을 말한다.
11. arm how to make boot loader를 참고해서 구현을 해주셨다고함.
12. fw를 다운로드하는 pc프로그램에서도 fw jump후에 통신 포트를 끊어줘야하는 필요성이 있다.
13. 점프된 프로그램을 디버깅하려면 부트로더 디버깅옵션에서 점프될 프로그램을 심볼만 로드되도록 체크해서 add해준다.
14. Start address가 변경된 펌웨어는 디버그가 끝나면 동작하지 않음 0x8000000으로 이동해서 그런것일까
15. download program 작성중 binary reader 사용중

# DAY 1 [23.03.07]
1. my flash library 작성중 write는 간단히 구현 하였으나 erase에서 어려움 겪는중
2. https://www.st.com/resource/en/reference_manual/rm0383-stm32f411xce-advanced-armbased-32bit-mcus-stmicroelectronics.pdf 에서 f411ce의 섹터를 확인중
3. Markup 줄바꿈을 하려면 스페이스바 2칸을 라인끝에 추가한다.
4. flash 라이브러리를 이해하였다. 구현은 이러하다.  
flash init 함수에서 페이지 또는 섹터의 start address정보와 크기를 입력한다. 이는 칩마다 다르다.  
sector 또는 page데이터와 erase하려는 데이터의 address, legth를 계산하여  
어떤 페이지부터 지울것인지 지울 페이지의 길이는 어떠한지를 기록할 struct를 만들어 erase ex함수에 리턴한다.  
write함수는 특정 address에 write하면된다.
5. flash bank 길이를 알아냄 1개이다. 칩 벤더에따라서 bank길이가 달라진다. bank에 위치하는 flash address도 달라질것으로 보인다.
6. flash.c를 ap_flash.c로 변경하였고 search sector 함수를 변경중에 있음.
7. freeRtos동작중에 debug연결이 안되는 문제가 있다. debug reset option을 none으로 할 시 동작한다.  
![image](https://user-images.githubusercontent.com/48020698/223339053-e35ffb91-2886-4f49-8fa7-ea6c67ee4f1e.png)

# DAY 0 [23.03.06]
1) init project
2) project folder src 폴더로 생성후 nested folder exclude를 해제해야 ide에서 인식하는것 확인
3) free rtos사용하기위해 systick을 tim3으로 변경
4) main clk을 100MHz에서 96MHz로 변경하여 48MHz usb에 전달할 수 있도록함
5) free rtos example include하여 자료조사 중
6) https://www.youtube.com/watch?v=muOL9SH0p9g&list=PLfIJKC1ud8gj1t2y36sabPT4YcKzmN_5D 에서 자료조사중..
7) Task define, task handler에 create된 task 리턴하여 led blink 동작확인  
8) USB READ WRITE RAM 동작 확인(https://www.youtube.com/watch?v=Us_sTdGGcOQ&list=PLfIJKC1ud8gjRFhmPHEKuJlR6aDKeAFhM 참고하였음)
9) 접속하는 window 환경이 달라지면 lds 파일 include path가 변경되어 빌드가 되지 않는 현상이 있음