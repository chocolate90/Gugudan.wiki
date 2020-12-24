## 반복문 While

```
import java.util.Scanner;

public class gugudan3 {
	public static void  main(String[] args) {
		System.out.println("몇 단을 출력할까요?");
		Scanner scan = new Scanner(System.in);
		int i = 1; // 변수 선언
		int n = scan.nextInt();
		while(i < 10) // 조건 입력 {
			System.out.println(n + " x " + i + " = " + n*i);
			i++; // 변수 업데이트 
		}
	}
}
```