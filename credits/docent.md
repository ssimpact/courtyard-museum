# 도슨트 서온의 한국어 해설

서온은 이 전시의 가상 도슨트다. 작품별로 새로 쓴 한국어 원고를 Supertonic 3의 기본 음색 F2로 합성했다. 시대별 다섯 코스와 지역별 다섯 코스의 녹음 30개 모두 같은 음색을 사용한다. 원고와 소장 기록의 연결은 `src/docent-tours.js`의 작품 ID에서 확인할 수 있다.

서온의 초상은 도슨트 화면을 위해 새로 생성한 AI 일러스트다. 전시 작품 227점의 집계에서는 제외했다.

음성 합성은 로컬에서 수행했다. 전시에는 합성 결과인 MP3만 배포한다. 모델 공개자는 라이선스 제6조에서 해당 조항이 정한 범위 내에서 생성 결과에 대한 권리를 주장하지 않는다고 밝힌다. 재생 화면에는 합성 음성임을 표시한다. [Supertonic 3 모델 카드](https://huggingface.co/Supertone/supertonic-3/tree/3cadd1ee6394adea1bd021217a0e650ede09a323) · [모델 이용 조건](https://huggingface.co/Supertone/supertonic-3/blob/3cadd1ee6394adea1bd021217a0e650ede09a323/LICENSE)

녹음 설정은 Supertonic Python 1.3.1, 언어 `ko`, 속도 1.0, 품질 단계 10이다. 파일은 44.1 kHz 모노 MP3이고, 원고에 나오는 연도와 세기는 한국어 수사로 풀어 읽었다. 원고가 바뀌면 `public/assets/docent/{코스 ID}-{작품 ID}.mp3`도 함께 갱신한다.
