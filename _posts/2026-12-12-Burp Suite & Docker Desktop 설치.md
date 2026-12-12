# Prerequisites
> **Burp Suite**  
https://portswigger.net/burp/communitydownload

> **Docker Desktop**  
https://www.docker.com/products/docker-desktop

# Issues
지원하지 않는 에디션 및 버전

```
Edition: Windows 10 IoT Enterprise LTSC
Version: 21H2 
```

# Troubleshooting
[Reddit 원본 댓글](https://www.reddit.com/r/docker/comments/1prxfo6/comment/ohfa8yy/?tl=ko)

```
이게 아직 너한테도 문제인지 모르겠는데, 내가 했던 방법은 이거야:

1. 레지스트리 편집기 열기 ([win]+[r] 누르고 'regedit' 입력)
2. 파일 -> 내보내기 해서 백업 만들기
3. 왼쪽 패널에서 HKEY_LOCAL_MACHINE\SOFTWARE\Microsoft\WindowsNT\CurrentVersion 으로 이동해 (CurrentVersion "폴더"를 클릭하면 오른쪽에 관련 키들이 보일 거야)
4. CurrentBuild랑 CurrentBuildNumber 키 값을 어딘가에 적어두고, CurrentBuild를 더블클릭해서 19045로 바꾸는 식으로 변경해. 마찬가지로 DisplayVersion의 현재 값을 적어두고 22H2로 변경해.
5. Docker Desktop 설치 프로그램 시작
6. 세 개의 키 값을 원래대로 되돌려 놔.

도움이 됐으면 좋겠네.
```

<div style="background-color: #1f3323; border-radius: 8px; padding: 16px 20px; color: #e2e8e4; line-height: 1.7; margin: 16px 0;">
  <div style="color: #3fb950; font-weight: bold; margin-bottom: 8px;">💡 요약</div>
  <ol style="margin: 0; padding-left: 20px;">
    <li><code>cmd</code> → <code>regedit</code></li>
    <li><code>HKEY_LOCAL_MACHINE\SOFTWARE\Microsoft\WindowsNT\CurrentVersion</code> 이동</li>
    <li><code>CurrentBuild</code>, <code>CurrentBuildNumber</code>, <code>DisplayVersion</code> 키 값 백업</li>
    <li><code>CurrentBuild</code>, <code>CurrentBuildNumber</code> 키 값 변경 → <code>19045</code></li>
    <li><code>DisplayVersion</code> 키 값 변경 → <code>22H2</code></li>
    <li>Docker Desktop 설치 후 키 값 원상복구</li>
  </ol>
</div>