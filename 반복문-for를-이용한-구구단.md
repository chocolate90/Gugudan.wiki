## 반복문 for

```
import java.util.Scanner;

public class gugudan4 {
	public static void main(String[] args) {
		System.out.println("몇 단을 출력할까요?");
		Scanner scan = new Scanner(System.in);
		int n = scan.nextInt();
		// 1. 변수 선언 2. 조건 입력 4. 변수 업데이트
                for (int i = 1; i < 10; i++) {
			// 3. 출력
                        System.out.println(n + " x " + i + " = " + n*i);
		}
	}
}

```