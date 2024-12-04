## ⚠️ 문제 상황
snackBar를 호출하는 과정에서 너무나 많은 요청이 있을 경우 계속해서 스낵바가 뜨는 경우가 있었다.

https://github.com/user-attachments/assets/2c1878b1-ce01-46fa-9635-d8b735a51175

또한 MainScreen에서 SnackBar를 처리하고 있기 때문에 하위 스크린에서 SnackBar를 실행시키기 위해서는

Props Drilling으로 Lambda를 함수의 인자로 계속해서 전달해 주어야 했다.

<img width="938" alt="Untitled (23)" src="https://github.com/user-attachments/assets/f516dca5-4cea-4f6f-89cf-98bb0ea6e340">

이를 해결하기 위해 한가지 방법을 생각해 냈다.

<img width="1264" alt="Untitled (24)" src="https://github.com/user-attachments/assets/d93f857c-c737-4794-93cc-ac855ecd0f2a">
