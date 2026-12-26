# hirari-voices

일본어 학습 앱 히라리에서 내려받는 단어·문장·활용형 음성입니다.

- `v1/index.json`: 받을 수 있는 묶음의 목록 (이름, 크기, SHA-256)
- `v1/*.pack`: 음성 묶음

## 묶음 파일의 모양

`"HVP1"` · 목록의 길이(UInt32, 리틀 엔디언) · 목록 JSON · 소리들(AAC, 24kHz, 채널 하나)

목록 JSON의 `clips`는 `"가나|표기"` 또는 `"가나"`를 소리의 `[시작, 길이]`(바이트, 목록 바로 뒤부터)로 잇습니다.

## 출처와 이용 조건

음성은 [VOICEVOX](https://voicevox.hiroshiba.jp/)로 만들었습니다.

- **VOICEVOX:四国めたん** (단어·문장·활용형)

이 음성을 쓰려면 위 출처를 밝히고 [VOICEVOX 이용 약관](https://voicevox.hiroshiba.jp/term/)과 [음성 이용 약관](https://zunko.jp/con_ongen_kiyaku.html)을 지켜야 합니다. 다른 사람에게 다시 쓰게 할 때도 같은 조건을 알려야 합니다.
