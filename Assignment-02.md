1. 국가공간정보포털 오픈마켓에서 연속지적_부산(SHP)를 다운받는다.
![image](https://github.com/Oujins/oujin/assets/143975984/c8745d0b-2887-4413-9df3-68a4f9c9ac1e)


2. QGIS에서 벡터데이터를 불러오기 위해 '레이어-레이어 추가-벡터레이어-추가'를 선택하고 벡터 데이터 셋에서 shp파일을 선택한다. 


3. 좌표계를 'Korea 2000 / Central Belt 2010'로 설정한다. 
![image](https://github.com/Oujins/oujin/assets/143975984/6d4cb4b8-4284-4a17-a6a3-72e7fa7737ac)


4. 데이터 수집을 위해 부산공공데이터포털에서 원하는 데이터를 선택하고 .cvs 파일로 다운 받는다.
![image](https://github.com/Oujins/oujin/assets/143975984/1beca80b-0ce3-4426-9c4d-1edadcfa92aa)


5. 다운받은 파일을 추가하기 위해 '구분자로 분리된 텍스트 레이어 추가'를 선택한다.


6. 자료를 불러오고 x필드를 경도, y필드를 위도로 설정한다. 
예시 데이터에 사찰명, 법명 등이 나와있는 것을 알 수 있다. 
![image](https://github.com/Oujins/oujin/assets/143975984/05f17d76-e7bb-4854-bca2-33685b2de21f)


7. 메인화면에 표시되어있는 것이 보인다.
![image](https://github.com/Oujins/oujin/assets/143975984/f56fd223-ab4c-403f-8636-279a3cb3030c)
![image](https://github.com/Oujins/oujin/assets/143975984/4f1c61f3-ec93-467f-8686-3341cb3e0b31)


8. 지오레퍼런싱을 위해 '플러그인-플러그인관리및설치' 에서 'GDAL 지리참조자'를 선택한다
![image](https://github.com/Oujins/oujin/assets/143975984/249a90a1-e757-4300-8e06-9bb474d8ece6)


9. 직접 지역을 찾아 10여개 정도 설정 후 확인을 누른다.
![image](https://github.com/Oujins/oujin/assets/143975984/573f06df-bc09-427f-ba3d-cea443bfc5a0)


10. 지오레퍼런싱 시작을 누르고 설정창이 나오면 다음과 같이 세팅한다.
![image](https://github.com/Oujins/oujin/assets/143975984/843a82cd-c25c-47be-9fb0-06e8f961abc6)


11. 지오레퍼런서 설정 창에서 포인트 팁을 다음과 같이 설정한다. 
![image](https://github.com/Oujins/oujin/assets/143975984/d01d6713-97d7-4949-8e5c-412fe6f2a0ea)


12. 레이어 투명도를 적당히 조정한다.


13. 다음은 지오레퍼런싱한 결과이다.
![image](https://github.com/Oujins/oujin/assets/143975984/4f791867-d439-4f00-bf28-cb17f6d84bc3)


불러온 파일 이미지의 해상도가 낮았기 때문에 정확한 좌표 설정이 어렵다.
좌표를 찍는 과정에서 부호를 착각하여 조금 밑에 설정을 해 다소 밑으로 치우친 것 같지만
그럼에도 불구하고 정확한 결과가 나왔다. 


