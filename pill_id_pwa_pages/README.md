# 알약 식별 PWA — Pages 설치 버전

## 설치/배포(권장: GitHub Pages)
1) GitHub 공개 저장소 생성 (예: pill-id-pwa)
2) 이 폴더 전체 업로드
3) Settings → Pages → Deploy from a branch → main / root 선택
4) 배포 주소(예: https://<계정>.github.io/pill-id-pwa/)로 접속
5) iPhone Safari에서 열고 → 공유 → 홈 화면에 추가

## 사용
- 첫 실행 시 OCR 자산을 CDN에서 받아 **캐시**합니다 (SW).
- 이후 오프라인에서도 OCR 가능.
- 식약처 API 조회는 키가 필요하며 네트워크가 필요합니다.
