### 1. 가상환경 생성
<img width="1750" height="316" alt="image" src="https://github.com/user-attachments/assets/c0f6fcda-bf7a-4a5e-9e40-fed5f9d55b8c" />
새로 가상환경을 생성하였다. 가상환경 이름은 swproject로 한다.

### 2. 저장소 복제
<img width="2286" height="314" alt="image" src="https://github.com/user-attachments/assets/a30bb707-f16e-4b8c-b025-c3b6bb121fc2" />
오픈소스 주소를 clone 하였다.

### 3. 패키지 설치
<img width="2160" height="338" alt="image" src="https://github.com/user-attachments/assets/da1675b3-095d-49d0-95ed-e16a314d2b4d" />
<img width="2298" height="522" alt="image" src="https://github.com/user-attachments/assets/36671007-0d6f-4180-bcee-9c2a3b0960a4" />

프로젝트 실행에 필요한 패키지들을 설치하였다. requirements.txt 에서 필요한 패키지들을 설치하고 추가적으로 pandas도 설치한다.

### 4, 5.
<img width="415" height="739" alt="jellyfish" src="https://github.com/user-attachments/assets/5f2e96e0-dc63-4328-8cb4-cb76d7a9ba75" />
<img width="447" height="447" alt="kite" src="https://github.com/user-attachments/assets/2ff10049-1290-4547-90fb-85b641c75c0a" />
<img width="548" height="559" alt="scorpion" src="https://github.com/user-attachments/assets/32508b55-c645-4368-b306-35beb5c33bfc" />
<img width="638" height="480" alt="seasnake" src="https://github.com/user-attachments/assets/befc9e04-e7c5-4451-a14f-1416ef8d9ed8" />
<img width="515" height="388" alt="toucan" src="https://github.com/user-attachments/assets/7fc95d49-5b08-42d5-b332-adbcf0f33def" />

해파리, 연, 전갈, 바다뱀, 큰부리새(toucan) 총 5가지 사진을 이미지 분류 모델 (mobilenetv3_large_100)로 분석한다.































결과는 다음과 같다.
<img width="746" height="1362" alt="image" src="https://github.com/user-attachments/assets/8e7bf706-5779-4075-942c-1719813890f3" />
<img width="1144" height="1282" alt="image" src="https://github.com/user-attachments/assets/209c12ee-be0c-4a14-94df-d5fbc40e3778" />
<img width="1290" height="696" alt="image" src="https://github.com/user-attachments/assets/416bce7a-ac8a-44cd-8ac8-3efc8fd20392" />

해파리, 전갈, 바다뱀, 큰부리새는 정확하게 예측한 반면, 연은 우산이 제일 비슷하다고 분류하였다. 
여기서 정확도 수치가 눈에 띈다. 다른 사진에서는 평균적으로 0.9인 반면 연 사진에서는 비교적 낮은 수치(0.8~)로 출력되었음을 확인했다.

