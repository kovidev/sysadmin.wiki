# 목적

코비아키3는 [고품질 렌더링 이미지를 생성](https://www.kovi.com/lecture/manual_a3_pop.asp?c=09&s=01)하기 위해 [POV-Ray](http://www.povray.org/)라는 서드파티 프로그램에 의존합니다.

이 문서는 더 나은 고품질 렌더링 이미지를 만드는 POV-Ray 대체재를 소개하고 그로 인해 기대되는 효과와 한계를 설명합니다.

# 결론

개발 공수 없이, 현재보다 월등히 좋은 결과를 낼 수 있는, Pov-ray 대체재는 없습니다.

**하지만 어느 정도 개발 공수를 들이고, 지금보다 월등하지 않아도 좀 더 좋은 결과를 낼 거라 기대되는 대안은 있습니다.**

아래 목록은 POV-Ray를 대체할 수 있는 유력 후보입니다.

- [V-Ray](https://www.chaosgroup.com/kr): 상용
- [Yafaray](http://www.yafaray.org/): 공개 소프트웨어
- [Mitsuba](https://www.mitsuba-renderer.org/plugins.html): 공개 소프트웨어 
- [LuxRenderer](http://www.luxrender.net/en_GB/index): 공개 소프트웨어

# 개발 공수가 필요한 이유

아래 도식은 코비아키가 고품질 렌더링 이미지를 생성하는 과정을 나타냅니다.

```
-----------                -----------           ----------------
| 코비아키 | =============> | POV-Ray | ========> | 고품질 이미지 |
-----------   Scene File   -----------           ----------------
```

코비아키는 렌더링에 필요한 명령을 파일(Scene File)로 전달합니다.
POV-Ray는 파일을 읽어 이미지를 생성합니다.

위에서 열거한 후보 프로그램도 같은 과정을 따릅니다.
문제는 프로그램마다 파일 형식이 서로 다르다는 점입니다.
프로그램에 맞는 명령을 생성하는 모듈을 개발해야 하기 때문에 개발 공수가 들어갑니다.

# 월등히 나은 결과를 얻지 못하는 이유

POV-Ray보다 월등한 결과를 얻을 것이라 기대하기 힘든 이유는 아래와 같습니다.

- POV-Ray가 그렇게까지 열등한 프로그램은 아닙니다.
- 코비아키가 사용하는 라이브러리는 로우 폴리곤 모델입니다. 로우폴리곤 모델만 사용해서는 얻을 수 있는 품질에 한계가 존재합니다.
- 좋은 품질의 이미지를 얻어내려면 렌더링 명령을 상세하게 내려야 하는데 이는 코비아키가 가진 기능 안에서는 구현이 어렵습니다.

# 기타

POV-Ray를 대체재는 반드시 아래 2가지 요건을 만족해야 합니다. 물론 위 후보는 조건을 모두 만족합니다.

- 코비아키가 자유롭게 실행할 수 있는 독립실행형 프로그램일 것 (exe 파일이 존재할 것, 맥스나 마야 플러그인은 안 됨)
- 렌더링에 필요한 명령을 파일로 받고 그 파일의 형식은 공개되어있을 것

# 레퍼런스

- [VRay Scene File Format](http://help.chaosgroup.com/vray/help/maya/sdk22/vrscene_format.html)
- [Yafaray Scene File Format](http://www.yafaray.org/development/documentation/XMLspecs)
- [Mitsuba Documantation](http://www.mitsuba-renderer.org/releases/current/documentation.pdf)
- [LuxRenderer Scene File Format](http://www.luxrender.net/wiki/Scene_file_format)

