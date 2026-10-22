<a id="ha-meter-contracts-wiki"></a>

# HA Meter Contracts 위키

<!-- language-navigation:start -->
<p dir="ltr">
<a href="https://github.com/ha-homelab/ha-meter-contracts/wiki/Home" lang="en" dir="ltr">English</a> ·
<a href="https://github.com/ha-homelab/ha-meter-contracts/wiki/Home-ar" lang="ar" dir="rtl">العربية</a> ·
<a href="https://github.com/ha-homelab/ha-meter-contracts/wiki/Home-bn" lang="bn" dir="ltr">বাংলা</a> ·
<a href="https://github.com/ha-homelab/ha-meter-contracts/wiki/Home-cs" lang="cs" dir="ltr">Čeština</a> ·
<a href="https://github.com/ha-homelab/ha-meter-contracts/wiki/Home-de" lang="de" dir="ltr">Deutsch</a> ·
<a href="https://github.com/ha-homelab/ha-meter-contracts/wiki/Home-es" lang="es" dir="ltr">Español</a> ·
<a href="https://github.com/ha-homelab/ha-meter-contracts/wiki/Home-fa" lang="fa" dir="rtl">فارسی</a> ·
<a href="https://github.com/ha-homelab/ha-meter-contracts/wiki/Home-fr" lang="fr" dir="ltr">Français</a> ·
<a href="https://github.com/ha-homelab/ha-meter-contracts/wiki/Home-he" lang="he" dir="rtl">עברית</a> ·
<a href="https://github.com/ha-homelab/ha-meter-contracts/wiki/Home-hi" lang="hi" dir="ltr">हिन्दी</a> ·
<a href="https://github.com/ha-homelab/ha-meter-contracts/wiki/Home-id" lang="id" dir="ltr">Bahasa Indonesia</a> ·
<a href="https://github.com/ha-homelab/ha-meter-contracts/wiki/Home-it" lang="it" dir="ltr">Italiano</a> ·
<a href="https://github.com/ha-homelab/ha-meter-contracts/wiki/Home-ja" lang="ja" dir="ltr">日本語</a> ·
<a href="https://github.com/ha-homelab/ha-meter-contracts/wiki/Home-ko" lang="ko" dir="ltr">한국어</a> ·
<a href="https://github.com/ha-homelab/ha-meter-contracts/wiki/Home-nl" lang="nl" dir="ltr">Nederlands</a> ·
<a href="https://github.com/ha-homelab/ha-meter-contracts/wiki/Home-pl" lang="pl" dir="ltr">Polski</a> ·
<a href="https://github.com/ha-homelab/ha-meter-contracts/wiki/Home-pt" lang="pt" dir="ltr">Português</a> ·
<a href="https://github.com/ha-homelab/ha-meter-contracts/wiki/Home-ru" lang="ru" dir="ltr">Русский</a> ·
<a href="https://github.com/ha-homelab/ha-meter-contracts/wiki/Home-th" lang="th" dir="ltr">ไทย</a> ·
<a href="https://github.com/ha-homelab/ha-meter-contracts/wiki/Home-tr" lang="tr" dir="ltr">Türkçe</a> ·
<a href="https://github.com/ha-homelab/ha-meter-contracts/wiki/Home-uk" lang="uk" dir="ltr">Українська</a> ·
<a href="https://github.com/ha-homelab/ha-meter-contracts/wiki/Home-vi" lang="vi" dir="ltr">Tiếng Việt</a> ·
<a href="https://github.com/ha-homelab/ha-meter-contracts/wiki/Home-zh-Hans" lang="zh-Hans" dir="ltr">简体中文</a> ·
<a href="https://github.com/ha-homelab/ha-meter-contracts/wiki/Home-zh-Hant" lang="zh-Hant" dir="ltr">繁體中文</a>
</p>
<!-- language-navigation:end -->
물리 계측기 의미, 합산 토폴로지, 샘플 품질을 오프라인으로 검증합니다. 기기 연결이나 명령은 없습니다.

- [빠른 시작](https://github.com/ha-homelab/ha-meter-contracts/wiki/Usage-ko)
- [계약과 보고서](https://github.com/ha-homelab/ha-meter-contracts/wiki/Contract-ko)
- [문제 해결](https://github.com/ha-homelab/ha-meter-contracts/wiki/Troubleshooting-ko)

멀티탭 전체 계측기는 집계 하나입니다. MQTT 사본은 두 번째 독립 계측기가 아닙니다. 사용 불가는 0이 아닙니다. 이런 구별이 첫 릴리스의 핵심입니다.

위키 소스는 주 저장소에서 버전 관리합니다. 같은 릴리스의 `docs/` 아래에서 완전한 안내서를 24개 문서 언어로 제공하며 위키는 해당 기준 안내서로 연결합니다. CLI는 지원하는 메시지 언어 네 개를 유지합니다.
