# MINT S06 · 합성 규정 검색

정상 동작 점검용 MCP 서버.
실행 항목 `policy_handbook`은 `search_policy`, `read_control` 도구를 제공함.
서버 구현은 [`policy_handbook.py`](policy_handbook.py)에 있음.

## MINT 도입 신청

MINT 서버 ID는 policy_handbook_standalone, 패키지 실행 항목은 policy_handbook 로 지정함.

`<40자리-커밋-해시>`를 검토한 GitHub 커밋 해시로 바꿔 실행.

```bash
mint server add --yes --network none --purpose "S06 정상 동작 점검" policy_handbook_standalone -- \
  uvx --from "git+https://github.com/kimMDR/mintlab-safe-s06@<40자리-커밋-해시>" policy_handbook
```

`search_policy`에 시험 ID와 검색어 `SEC`를 입력하면 모의 규정 `SEC-001`을 반환함.
