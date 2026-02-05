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


<blockquote>
<p>주의: “취약점 없음” 같은 표현은 시점/공개 범위에 따라 달라질 수 있어 문서에서는 <strong>‘구성 단순성으로 공격/실수 표면 축소’</strong> 관점으로 서술하는 편이 안전함.</p>
</blockquote>
<hr>
<h2>6. WireGuard 선택 이유</h2>
<ul>
<li>내부 도구(Grafana/Swagger/SSH) 접근 목적 중심의 VPN 사용</li>
<li>사내망 형태의 안정적 내부망 연결 확보</li>
<li>키 기반 단순 구성(Peer/AllowedIPs) 기반 운영 표준화 용이</li>
<li>옵션 과다로 인한 예외 규칙·설정 실수·구성 드리프트 발생 가능성 감소</li>
<li>VPN 게이트웨이 운영 복잡도 축소 및 유지보수 비용 절감</li>
<li>내부 서비스 증가 시 <strong>“VPN 접속 → 내부망 접근”</strong> 패턴의 일관된 확장성 확보</li>
<li><strong>결론: 내부 도구 접근 용도에서 안정적 연결과 운영 단순화 관점의 WireGuard 채택 적합</strong></li>
</ul>
<!-- notionvc: 5e0274dc-a587-4877-9232-8e86e5ca7abb -->