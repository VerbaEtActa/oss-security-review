# 오픈소스 보안 검토

한국에서 만들어졌거나 한국에서 널리 쓰이는 오픈소스 프로젝트의 보안 취약점을 검토하는 비영리 프로젝트입니다. [Verba et Acta](https://github.com/VerbaEtActa)가 운영하며, 정부·공공기관이나 기업과는 관계가 없습니다.

*A non-profit security review project for Korean open-source software. Findings are reported privately to maintainers and published only after a fix.*

## 신청

- **대상** — GitHub 별 10개 이상이거나 실제 사용처가 확인되는 프로젝트. 메인테이너가 아니어도 신청할 수 있습니다. 여기에 해당하지 않는 것 같아도 편하게 보내 주세요. 순서는 뒤로 밀리더라도 검토 대상에 넣습니다.
- **방법** — 편한 쪽으로 보내 주시면 됩니다.
  - 이 저장소의 [이슈](../../issues/new/choose): 프로젝트 주소만 적어 주세요.
  - 메일: verba.et.acta@proton.me
- 신청한 사실이 공개되기를 원하지 않으면 메일로 보내 주시기 바랍니다. 이슈는 누구나 볼 수 있습니다.
- **이슈에 취약점 내용을 적지 마십시오.** 이미 알고 있는 취약점이나 의심되는 부분은 메일로만 보내 주시기 바랍니다.

## 진행 방식

1. **접수** — 이슈로 받은 신청은 접수를 확인하고 모두 같은 문구로 닫습니다. 닫혔다는 것은 접수됐다는 뜻일 뿐, 검토 여부나 결과와는 관계가 없습니다.
2. **검토** — 공개된 소스 코드를 읽고, 필요하면 직접 띄운 로컬 환경에서만 재현합니다. 운영 중인 서버나 서비스는 건드리지 않습니다.
3. **제보** — 취약점을 찾으면 메인테이너에게만 비공개로 알립니다. 신청자가 메인테이너가 아니면 신청자에게는 결과를 알리지 않습니다.
4. **공개** — 패치가 배포된 뒤에 아래 기록에 남깁니다. 제보일로부터 30일 동안 응답이 없으면 공개하며, 응답이 있으면 공개 시점을 협의합니다.

어떤 프로젝트를 검토하고 있는지, 검토가 어디까지 진행됐는지는 밝히지 않습니다. 묻는 연락에도 답하지 않습니다. 검토 중인 대상이 알려지면 그것만으로 공격자에게 단서가 되기 때문입니다.

## 알아 두실 점

- 혼자 남는 시간에 하는 일이라 모든 신청을 검토하지는 못하며, 순서와 기한을 약속하지 않습니다.
- 검토를 마쳤다는 것이 취약점이 없다는 보증은 아닙니다.
- 돈이나 보상을 요구하지 않고, 받지도 않습니다. 검토나 비공개를 대가로 돈을 요구하는 연락을 받았다면 Verba et Acta를 사칭한 것입니다.

## 기록

조치가 끝나 공개할 수 있게 된 건만 남깁니다.

<table>
<tr><th>공개일</th><th>프로젝트</th><th>내용</th><th>조치</th></tr>
<tr><td rowspan="3">2026-11-29</td><td rowspan="3"><a href="https://github.com/dvdsvds/MDesk">Mdesk</a></td><td>미리보기에서 문서의 글자가 이미지 속성으로 바뀌어 창 전체를 덮을 수 있는 문제 (<a href="https://github.com/dvdsvds/MDesk/security/advisories/GHSA-mg9f-g6m7-v2cm">GHSA-mg9f-g6m7-v2cm</a>)</td><td rowspan="3">v3.2.0에서 수정</td></tr>
<tr><td>Python 코드 블록이 작업 공간의 파일을 네트워크로 보낼 수 있는 문제 (<a href="https://github.com/dvdsvds/MDesk/security/advisories/GHSA-p35x-vcq5-f93w">GHSA-p35x-vcq5-f93w</a>)</td></tr>
<tr><td>GitHub 연결에서 역슬래시가 든 파일 이름이 Windows에서 연결 폴더 밖에 저장되는 문제. 배포판에서는 도달할 수 없었음 (<a href="https://github.com/dvdsvds/MDesk/security/advisories/GHSA-7ghm-wmmj-m2ch">GHSA-7ghm-wmmj-m2ch</a>)</td></tr>
<tr><td rowspan="5">2026-11-30</td><td rowspan="5"><a href="https://github.com/cloim/Naru">Naru</a></td><td>컨테이너가 관리 API 토큰을 얻어 Windows 호스트의 파일에 접근할 수 있는 문제 (<a href="https://github.com/cloim/Naru/security/advisories/GHSA-wjr8-9w4x-qv4w">GHSA-wjr8-9w4x-qv4w</a>)</td><td rowspan="5">v0.2.17에서 수정</td></tr>
<tr><td>확장 UI 서버에서 인증 없이 임의 파일을 읽을 수 있는 문제 (<a href="https://github.com/cloim/Naru/security/advisories/GHSA-23x8-g6jw-hv6f">GHSA-23x8-g6jw-hv6f</a>)</td></tr>
<tr><td>컨테이너 이미지의 라벨에 적힌 Compose 경로를 그대로 믿는 문제 (<a href="https://github.com/cloim/Naru/security/advisories/GHSA-x3xr-4q2x-6rfv">GHSA-x3xr-4q2x-6rfv</a>)</td></tr>
<tr><td>GPU 훅이 이미지 안의 ldconfig를 루트 권한으로 실행하는 문제 (<a href="https://github.com/cloim/Naru/security/advisories/GHSA-w463-94j2-55vh">GHSA-w463-94j2-55vh</a>)</td></tr>
<tr><td>포트 중계와 에이전트 제어 채널에 인증이 없어 컨테이너가 다른 컨테이너의 포트를 가로챌 수 있는 문제 (<a href="https://github.com/cloim/Naru/security/advisories/GHSA-pxx8-8986-wrq4">GHSA-pxx8-8986-wrq4</a>)</td></tr>
</table>
