# Fork and Clone Repository
<p align="right">작성자: 박정훈</p>

## Fork Repository
여러 레포 정책이나 권한 제한이 있는 SWPP의 레포지토리 대신, 해당 레포를 fork하여 개인 레포에서 작업하면 보다 더 유연하게 작업할 수 있음
- remote `upstream`: SWPP의 원래 레포
- remote `origin`: SWPP의 레포를 fork한 개인 계정의 레포
Github의 `upstream` 레포에서 `fork`를 눌러 개인 계정으로 가져올 수 있음
<p align="center">
<img width="665" alt="image" src="https://github.com/user-attachments/assets/cdbabe03-9894-4709-aac9-81a40191d4eb">
</p>
개인 레포에서 작업 후, 완료된 작업은 `upstream` 레포에 pull request를 업로드하여 contribute 가능

### Fork `dev`
처음 fork하면 `upstream`에 있는 다른 branch들이 `origin`에는 보이지 않음. 개인 레포에서 manual하게 새 branch를 생성하여 `upstream`의 branch에 연결
<p align="center">
<img width="300" alt="image" src="https://github.com/user-attachments/assets/abe0ca94-9e56-4ba2-9243-c586c1a0b669">
</p>

## Clone Repository
개인 레포 (`origin`)을 local로 clone
```
git clone <repo-url>
```