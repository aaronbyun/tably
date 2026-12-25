# Tably 설치 파일

Tably는 검색한 목록을 표로 모아 주는 브라우저예요. 소개와 사용법은 **https://tably.page** 에 있어요.

이 저장소는 설치 파일 배포 전용이에요. 설치 파일은 [Releases](https://github.com/aaronbyun/tably/releases)에 올라가고, 내려받기는 **https://downloads.tably.page** 를 통해 안내돼요.

## 받은 파일이 진짜인지 확인하기

모든 릴리스에는 `SHA256SUMS`(파일마다 SHA-256)와 `SHA256SUMS.sig`(Tably 릴리스 키로 만든 Ed25519 서명)가 있어요. 공개 키는 이 저장소의 [`tably-release.pub`](tably-release.pub)이고, 같은 키가 https://www.tably.page/tably-release.pub 에도 있어요. 두 곳의 키가 같은지 먼저 보세요.

```sh
openssl pkeyutl -verify -pubin -inkey tably-release.pub -rawin -in SHA256SUMS -sigfile SHA256SUMS.sig
shasum -a 256 -c SHA256SUMS --ignore-missing     # Windows: certutil -hashfile <파일> SHA256
```

`Signature Verified Successfully`와 받은 파일의 `OK`가 나와야 해요. 다른 곳에서 받은 파일은 쓰지 마세요.

앱의 자동 업데이트도 설치 전에 같은 서명과 SHA-256을 확인하고, 맞지 않으면 설치하지 않아요.

---

# Tably installers

Installers for Tably (https://tably.page). Files are on [Releases](https://github.com/aaronbyun/tably/releases) and linked from https://downloads.tably.page. Every release has `SHA256SUMS` and an Ed25519 signature `SHA256SUMS.sig`; verify with [`tably-release.pub`](tably-release.pub) (also at https://www.tably.page/tably-release.pub) using the commands above.
