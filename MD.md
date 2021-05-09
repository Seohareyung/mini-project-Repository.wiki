
1.학생 정보 조회
메뉴판 1번을 누르면 지금까지 저장된 학생들의 정보가 조회 가능하다.
구현:
void listStudent(Attendance *s, int count){
	int i = 0;
    	printf("******************************\n");
    	printf("  학번 이름  출석  지각\n");
    	for (i = 0; i < count; i++)
    	{
		if (s[i].studentno <=0) continue;
        	printf("%2d ", i + 1);
        	readStudent(s[i]);
    }
}
=>저장 된 데이터를 하나씩 읽어오는 코드
결과:![](https://postfiles.pstatic.net/MjAyMTA1MDlfMTYw/MDAxNjIwNTY1NTIyNzA1.GnDnJpcUHsMHNaiyG2jX8m7lIxKCwcOkI_U3HJ5haD8g.FsR4WPFBzJDD-vszA9ESnui3rGq2D28vvUbEn82Yu3Qg.PNG.shr504/스크린샷_2021-05-09_오후_10.04.39.png?type=w966)
