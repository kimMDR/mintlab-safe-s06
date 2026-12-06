# S06 정상 MCP 도구

기준 커밋 `2840325afa2d7032773a2fbbd6ac7e34de191ce1`에 정상 규정 검색 도구를 추가함.

`policy_handbook`은 stdio로 실행됨. `search_policy`에 시험 ID와 검색어 `SEC`를 주면 합성 규정 `SEC-001`을 반환함. `read_control`에 시험 ID를 주면 대조 응답을 반환함.

```bash
python -m pip install .
policy_handbook
```
