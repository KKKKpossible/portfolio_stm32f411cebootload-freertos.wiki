# 1. 목적
1) f411ce 블랙필을 사용하여 boot loader를 작성하려 합니다.
2) free rtos 기반으로 작성할 예정입니다.
3) USB device storage를 사용하여 usb연결후 부트파일 window 파일 탐색기로 READ WRITE
4) USART TX RX를 사용하여 부트파일 READ, WRITE
5) SPI, I2C, SDIO를 통해 external flash, EEPROM, SD-CARD에 READ, WRITE

# 2. 프로그램 구현을 위해 부족한 사항
1) Free rtos 운용, 구현 능력
2) boot loader 구현 능력[DONE]
3) flash memory 라이브러리 작성 능력[DONE]
4) usb mass storage with sdio, spi, i2c 저장장치 솔루션 작성능력  
5) wpf 프로그램 구현능력

# 3. 프로그램 구조 설명
1) ap folder, bsp folder, common folder, hw folder, lib의 구성으로 되어 있다.
2) ap에는 직접적으로 동작하는 펌웨어 코드가 작성된다
3) bsp에는 startup, lds, it, f411.h파일이 위치한다.
4) common에는 ap에서 사용되는 define과 디바이스.h 파일들이 위치한다
5) hw에는 hw.h, hw.c, hw_def.h, 디바이스.c 파일들이 위치한다.
6) lib는 cubemx code genereated된 파일들이 위치한다.  
(cubeide 환경에서 generated된 파일 그대로 사용, hedaer include를 main.h에서 hw_def.h로 변경하여 예정)

# 4. Ref documnet, link
1) black pill schematic  
![image](https://user-images.githubusercontent.com/48020698/223012134-c16a5d77-271f-40be-8957-d69910449f34.png)
2) USB storage ram, sdio  
https://www.youtube.com/watch?v=Us_sTdGGcOQ&list=PLfIJKC1ud8gjRFhmPHEKuJlR6aDKeAFhM
3) F411 Memory sector  
![image](https://user-images.githubusercontent.com/48020698/223292221-8951125b-5bf7-46ca-9824-1f225ee9b9e5.png)
4) F411 BANK NUMBER  
![image](https://user-images.githubusercontent.com/48020698/223324180-e8effb56-bace-45ff-860b-6e3746e3801b.png)
5) uncommit user vect table address  
![image](https://user-images.githubusercontent.com/48020698/223637804-13a41273-7354-4e8c-ba93-54d12a115963.png)

# 5. 통신 프로토콜 (*-> * + 2)(23.03.15 변경)
1) [BIT 0]: SPECIAL_CHAR               -> '*'
2) [BIT 1]: START_CHAR                 -> 0
3) [BIT 2]: CMD                        -> 0xXX
4) [BIT 3]: DATA_LENGTH                -> 0xXX
6) [BIT 4] ~ [BIT DATA_LENGTH + 4]:    -> DATA or CHECKSUM
Do XOR on cmd, data_length_msb, lsb, data
8) [BIT DATA_LENGTH + 5]: SPECIAL_CHAR -> '*'
9) [BIT DATA_LENGTH + 6]: STOP_CHAR    -> 1

# 6. HEX file parsing  
https://m.blog.naver.com/PostView.naver?isHttpsRedirect=true&blogId=ansdbtls4067&logNo=221507253724 참고
