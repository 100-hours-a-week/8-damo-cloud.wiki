<h1>SSM vs VPN, 그리고 Private + VPN 선택 과정</h1>
<h2>1. 배경 및 요구사항</h2>
<p>운영 서버(Prod)·개발 서버(Dev) 및 내부 도구(예: Grafana, Swagger)는 인터넷에 직접 노출하지 않고 운영자만 접근 가능한 경로 필요.</p>
<ul>
<li>내부 도구 접근 경로 비공개 유지 필요</li>
<li>운영자 접근 경로의 표준화 및 확장성 필요</li>
<li>향후 내부 서비스 증가를 고려한 일관된 접근 패턴 필요</li>
</ul>
<hr>
<h2>2. 운영 접근 방식 후보: SSM(Session Manager) vs VPN</h2>
<p>운영 접근 방식 후보를 <strong>SSM(Session Manager)</strong> 과 <strong>VPN(OpenVPN / WireGuard)</strong> 로 검토.</p>
<h3>2.1 SSM(Session Manager) 개념 및 특징</h3>
<ul>
<li>AWS가 제공하는 관리 채널을 통해 인스턴스에 세션 연결하는 방식</li>
<li>SSH 포트 오픈 없이 서버 접속 및 운영 가능</li>
<li>내부 웹(Grafana, Swagger, dev 페이지 등)은 포트포워딩으로 로컬에서만 터널링 접근 가능</li>
<li>IAM 기반 관리</li>
</ul>
<h3>2.2 VPN(OpenVPN/WireGuard) 개념 및 특징</h3>
<ul>
<li>운영자가 VPN에 접속하면 VPC 내부망에 들어온 것처럼 가상 사설 IP를 부여받는 방식</li>
<li>Grafana. Swagger, dev 페이지 등 내부 서비스에 내부망 경로로 직접 접근 가능</li>
<li>접근 정책을 <strong>VPN 접속 → 내부망 접근</strong>으로 통일 가능</li>
<li>내부 서비스가 늘어나도 확장 가능</li>
</ul>
<hr>
<h2>3. SSM과 VPN 비교 요약</h2>

구분 | SSM(Session Manager) | VPN(OpenVPN/WireGuard)
-- | -- | --
접근 모델 | 서버에 붙는 방식(세션/포트포워딩 중심) | 네트워크에 들어가는 방식(내 PC가 내부망 멤버처럼 동작)
내부 서비스 접근 | 로컬 포트포워딩으로 접근 | VPN 연결 후 내부 IP/도메인으로 다수 서비스 접근
확장 관점 | 서버 관리에 강점, 내부 서비스 증가 시 터널 관리 번거로움 가능 | 내부 서비스 증가 시 접근 통합이 쉬움
통제/권한 | IAM 기반 사람 단위 통제 | 계정 기반 사람 단위 + 네트워크 정책 결합

## 4. 최종 선택: VPN

SSM도 외부에 내부를 직접 공개하지 않고 운영자 접근을 가능하게 하지만, 다음 목표 때문에 VPN 방식을 우선 채택.

- 내부 서비스 증가 고려(모니터링, API 문서, 내부 관리 페이지, 내부 운영 API 등)
- 운영 패턴을 **VPN 접속 → 내부망 접근** 으로 표준화
- 내부 서비스가 늘어도 동일 방식으로 접근 통합 가능한 구조 필요
- 결론: 사내망처럼 한 번에 다 접근 가능한 구조 구축 목적 부합

<hr>
<h2>5. OpenVPN vs WireGuard 비교 요약</h2>
<p>(참고: NordVPN 비교 글 기반 정리 https://nordvpn.com/ko/blog/wireguard-vs-openvpn/?srsltid=AfmBOop7jYQ3wtdUrhHJbkx6aSEm07zYFJO6BIh039IrY63J95YL-fQu)</p>

<img width="1734" height="804" alt="image" src="https://github.com/user-attachments/assets/51c5f7bb-f188-49fb-9a02-b23ccd303e91" />

  | WireGuard | OpenVPN
-- | -- | --
성능 | 경량 구조 기반 효율적 동작 경향 | 상대적으로 무거운 구성 가능
암호화 | 고정된 현대적 암호군 중심(단순성) | 다양한 알고리즘/옵션(유연성)
구성 난이도 | 키 기반(Peer/AllowedIPs) 중심, 구성 단순 | 옵션 다양, 구성 복잡도 증가 가능
코드 규모 | 상대적으로 작은 편(감사/유지보수 유리) | 상대적으로 큰 편(옵션·구성 폭 넓음)
전송 계층 | UDP 중심 | UDP/TCP 지원(환경 제약 대응 유리)
호환성 | 일부 환경 제약 가능 | 범용 호환성 강점