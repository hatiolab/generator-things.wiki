# Component 만들기

Things Factory에서는 사용자가 직접 컴포넌트를 추가해서 사용할 수 있습니다. 하티오랩에서 원활한 컴포넌트 개발을 위해 프리셋을 제공합니다.

## 개발 환경 구성

먼저, [npm](https://www.npmjs.com/)을 사용하여 [Yeoman](http://yeoman.io/)과 [Yarn](https://yarnpkg.com/), generator-things를 설치합니다. ([NodeJS](https://nodejs.org/)가 설치되었다고 가정)

```bash
npm install -g yo yarn generator-things
```

설치가 끝나면 이제 새 프로젝트를 시작할 수 있습니다.

## 프로젝트 생성

먼저 작업할 디렉토리를 만듭니다.

```bash
mkdir things-scene-switch #디렉토리명은 'things-scene-' 으로 시작해야함
```

디렉토리로 이동하여 새 컴포넌트 프로젝트를 만듭니다.

```bash
cd things-scene-switch #디렉토리로 이동
yo things:incubator #새 프로젝트 생성
```

`yo things:incubator` 명령은 프로젝트의 기본 틀을 만듭니다. 하나의 프로젝트에는 컴포넌트를 여러개 구성할 수도 있습니다.  
컴포넌트의 구조는 크게 **컴포넌트 소스**, **탬플릿**, **에디터**로 나눌 수 있습니다.  

### 컴포넌트 소스 생성

컴포넌트의 소스에서는 컴포넌트가 수행할 동작과 화면에 어떻게 그려질지 결정합니다.  
아래 명령으로 컴포넌트 소스의 프리셋을 생성합니다.

```bash
yo things:scene-component #canvas 기반 컴포넌트
yo things:scene-html-component #HTML 기반 컴포넌트
```

> **NOTE** 컴포넌트 이름에 JavaScript 키워드를 사용하지 않도록 주의합니다.

컴포넌트를 생성하면 `src` 디렉토리에 컴포넌트 이름으로 스크립트 파일이 생성되고 `index.js` 파일에 임포트됩니다.  

### 탬플릿 생성

탬플릿에서는 생성한 컴포넌트를 모델러에 추가하고, 컴포넌트의 초깃값을 결정합니다.  
아래 명령어로 탬플릿을 생성합니다.

```bash
yo things:shell-template
```

```js
import icon from './my-component.png';

export default {
  type: 'my-component',
  description: 'my-component',
  group: 'etc',
  /* line|shape|textAndMedia|chartAndGauge|table|container|dataSource|IoT|3D|warehouse|form|etc */
  icon,
  model: {
    type: 'my-component',
    left: 10,
    top: 10,
    width: 200,
    height: 200,
    fillStyle: 'cyan',
    strokeStyle: 'darkgray'
  }
};
```

`templates` 디렉토리 아래에 스크립트와 PNG 이미지가 생성되고 `index.js` 파일에 임포트됩니다. 이미지 파일을 수정하여 컴포넌트 모음 막대에 표시할 이미지를 설정할 수 있습니다.

### 에디터 생성

에디터에서는 컴포넌트 속성창의 레이아웃을 구현합니다.

```bash
yo things:shell-editor
```

`src/editors` 디렉토리 아래에 스크립트가 생성되고 `index.js` 파일에 임포트됩니다.  
에디터를 추가하면 컴포넌트 소스의 `NATURE`를 수정하는 것으로 에디터 레이아웃을 사용할 수 있습니다.

`src/editors/index.js`:

```js
export default [{
  type: "my-component",
  element: MyComponentEditor.is
}];
```

`src/my-component.js`:

```js
const NATURE = {
  mutable: false,
  resizable: true,
  rotatable: true,
  properties : [{
    type: 'my-component', // 사용할 에디터 이름
    label: '',
    name: 'config'
  }]
}
```

## 테스트

개발 도중에 직접 서버를 띄워 컴포넌트 동작을 테스트할 수 있습니다.

```bash
yarn install #필요한 패키지 설치
yarn migration #샘플 데이터를 생성
yarn serve:dev #테스트 실행. -p [port] 옵션으로 포트 지정, 기본은 3000
```

실행이 완료되면 브라우저에서 [http://localhost:3000](http://localhost:3000)으로 접속해서 테스트할 수 있습니다.
