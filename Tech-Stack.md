# 기술

## Canvas (over SVG)
* SVG는 DOM nodes가 많아지면 느려지기 때문에 고려 대상이 아님.
* Canvas는 래스터 방식으로, 렌더링 성능은 해상도에 의존적임. 그러나 심각한 성능 저하는 없으며 4K 디스플레이에서도 우수한 결과를 보임.
* Canvas는 비트맵이므로 유저 인터랙션이 불가능함. 필요하다면 이벤트 핸들링을 추가적으로 구현해야 함.

## axios (over Fetch API)
* HTTP 요청이 잦은 특징 때문에 향후에 취소 기능이 필요해질 수도 있음. 그러나 Fetch는 현재 표준상으로 요청을 취소할 방법이 없음.
* HTTP 라이브러리는 언제든 쉽게 교체 가능하기 때문에 가장 범용적인 [axios]를 선택함.

## IndexedDB (over LocalStorage)
* API 스펙 상의 한계로, 로컬 캐싱이 필요함.
* localStorage는 공간의 제약이 심하며, 동기적이기 때문에 render blocking이 발생함.
* IndexedDB는 브라우저가 공간을 알아서 관리하며(Best effort 또는 Persistent 전략), 비동기적으로 동작함.
* IndexedDB low-level API를 직접 사용하는 것은 불편하므로, 대신 매우 가벼운 [IDB-Keyval]를 사용함.

# 개발도구

## 프로세스 관리
* GitHub의 [projects] 기능 이용.

## Package Manager
* yarn 대신 [npm5] 사용.

## Bundler
* webpack 사용.

## Transpiler
* Babel 사용.
* 타겟은 Chrome 61임.

## Linters
* eslint만 도입함.
* htmlhint, stylelint는 제외.

## CI
* Travis CI를 연동시킴.

# 문서화

## Wiki
* 현재 보고 있는 wiki.

## JSDoc
* 라이브러리 설명에 사용함.

[npm5]: https://yarnpkg.com/blog/2017/05/31/determinism/
[IDB-Keyval]: https://github.com/jakearchibald/idb-keyval
[axios]: https://github.com/mzabriskie/axios
[projects]: https://github.com/chatii2412/scatter-chart/projects