# 크렐로 파츠 MCP 서버: 규격 부품 STEP 파일과 STL 3D 모델

[English](README.md) | [한국어](README.ko.md)

[![크렐로 파츠, 규격 부품 3D 모델 무료 라이브러리](assets/creallo-parts.jpg)](https://parts.creallo.com)

**크렐로 파츠는 볼트, 베어링, 알루미늄 프로파일 같은 규격 부품을 이름, 품번, 치수로 찾는 MCP 서버입니다.** Claude, Codex, Cursor, VS Code, Gemini CLI에서 치수를 확인하고 STEP 파일이나 STL 파일을 받습니다. 부품을 모아 조립품 STEP 파일 하나로 만들고 BOM으로 정리할 수도 있습니다.

[크렐로 파츠](https://parts.creallo.com)에는 기계 · 로봇 부품 3D 모델이 약 24,000개 있습니다. MCP 연결과 파일 받기는 크렐로 계정이 있으면 무료입니다.

## 이렇게 물어보세요

- M5x16 스테인리스 육각렌치볼트를 찾아서 STEP 파일로 줘.
- 5.5mm 구멍에 두께 11mm를 조이려면 어떤 볼트, 와셔, 너트가 맞아?
- 3030 프로파일을 640mm로 자른 모델을 줘.
- 3030 프로파일로 500 x 400 x 300 프레임을 만들고 STEP 파일 하나와 BOM으로 정리해 줘.

## 설치

서버 주소는 `https://parts.creallo.com/mcp`입니다. 처음 연결할 때 브라우저에서 크렐로 계정으로 로그인합니다.

**Claude**: [Claude 마켓의 Creallo Parts](https://claude.ai/directory/connectors/creallo-parts)를 열고 연결합니다.

**Claude Code**

```
/plugin marketplace add creallo/creallo-parts
/plugin install creallo-parts@creallo
```

**Codex**

```
codex mcp add creallo-parts --url https://parts.creallo.com/mcp
codex mcp login creallo-parts
```

**Gemini CLI**

```
gemini extensions install https://github.com/creallo/creallo-parts
```

**VS Code**: [VS Code에 설치하기](https://vscode.dev/redirect?url=vscode%3Amcp%2Finstall%3F%257B%2522name%2522%253A%2522creallo-parts%2522%252C%2522type%2522%253A%2522http%2522%252C%2522url%2522%253A%2522https%253A%252F%252Fparts.creallo.com%252Fmcp%2522%257D)

**Cursor**: `~/.cursor/mcp.json`에 넣습니다.

```json
{
  "mcpServers": {
    "creallo-parts": { "url": "https://parts.creallo.com/mcp" }
  }
}
```

ChatGPT와 Gemini 앱은 [AI 연결 안내](https://parts.creallo.com/developers)를 보세요.

## 찾을 수 있는 부품

- [알루미늄 프로파일](https://parts.creallo.com/library?c=mat.profile): [2020](https://parts.creallo.com/p/CP-110813-0), [3030](https://parts.creallo.com/p/CP-110815-8), [4040](https://parts.creallo.com/p/CP-110795-3). 필요한 길이로 자른 모델을 받습니다.
- [볼트, 너트, 와셔](https://parts.creallo.com/library?c=fasten): [M5x16 육각렌치볼트](https://parts.creallo.com/p/CP-106440-3), [M10x20 육각볼트](https://parts.creallo.com/p/CP-104885-8), [M5 육각너트](https://parts.creallo.com/p/CP-103513-1)
- [베어링](https://parts.creallo.com/library?c=mot.bearing): [608ZZ](https://parts.creallo.com/p/CP-101037-0), [6201ZZ](https://parts.creallo.com/p/CP-100843-2), [LM8UU](https://parts.creallo.com/p/CP-107236-8)
- [LM가이드, 풀리, 커플링](https://parts.creallo.com/library?c=motion)
- [모터](https://parts.creallo.com/library?c=actuation): 스테핑 모터, 서보 모터, BLDC 모터, 감속기
- [센서와 카메라](https://parts.creallo.com/library?c=sense), [제어 보드](https://parts.creallo.com/library?c=brain)

[부품 찾기](https://parts.creallo.com/library)에서 치수와 3D 모델을 로그인 없이 볼 수 있습니다.

## 알아 두세요

- 계정마다 하루 500번, 1분 30번까지 부를 수 있고, 3D 모델은 하루 300개까지 받습니다.
- AI 앱은 부품 검색어, 부품 목록, 직접 보내기로 한 요청만 크렐로 파츠 서버로 보냅니다. 나머지 대화 내용은 저희가 볼 수 없습니다.
- 조립품과 BOM 결과에는 크렐로의 제작 서비스와 견적에 필요한 자료를 알리는 짧은 안내가 함께 나옵니다.
- 나사산은 모델에 없습니다. 제작 전에 중요한 치수는 제조사 도면으로 확인하세요.
- 상업용 설계에 쓸 수 있습니다. 라이브러리를 대량으로 받거나 다시 배포하거나 AI 학습에 쓸 수 없습니다. [이용 약관](https://parts.creallo.com/terms) · [개인정보처리방침](https://parts.creallo.com/privacy)
- 이 저장소에는 설치 파일만 있습니다. 3D 모델과 서버 코드는 없습니다. 설치 파일은 [MIT 라이선스](LICENSE)이며, 크렐로 이름과 로고, 라이브러리의 모델에는 적용되지 않습니다.

크렐로 파츠는 온라인 부품 제조 서비스 [크렐로](https://creallo.com/ko?utm_source=CrealloParts&utm_medium=webpage&utm_id=CrealloParts&utm_content=github)가 만듭니다. 문의: support@creallo.com
