## Vue2 => Vue3 (Options API → Composition API)

## 1. `E-01-instance.vue` 변경 

### 변경 요약

* `<script setup lang="ts">` 구문을 사용하여 Composition API를 활성화함.
* `export default` 객체와 `data()` 옵션을 제거하고 변수를 스크립트에 직접 선언함.
* 데이터가 변경되지 않으므로 반응형 `ref` 대신 `const`(상수)로 간결하게 처리함.
  ![E-01 스크린샷](./src/assets/E-01.png)

## 2. `E-02-reactive.vue` 변경

### 변경 요약

* `vue`로부터 `ref`, `computed`, `onMounted` 함수를 임포트함.
* `data()` 옵션을 `ref()`를 사용한 반응형 변수 선언으로 대체함.
* `computed` 옵션(객체)을 `computed()` 함수를 사용한 선언으로 대체함.
* `mounted()` 라이프사이클 훅을 `onMounted()` 함수로 대체함.
* `this.변수명`으로 접근하던 방식을 `.value` 속성(예: `firstName.value`)으로 접근하도록 수정함.
  ![E-02 스크린샷](./src/assets/E-02.png)

## 3. `E-03-binding.vue` 변경

### 변경 요약

* `vue`로부터 `ref` 함수를 임포트함.
* `data()`의 모든 속성(`message`, `id`, `password`)을 `ref()`를 사용한 반응형 변수로 대체함.
* `<template>`에 있던 인라인 화살표 함수를 `<script setup>` 내의 `const` 함수(`showMessage`)로 분리함.
* 함수 내부에서 `this` 대신 `.value`를 사용하여 `ref` 변수 값을 조작하도록 수정함.
  ![E-03 스크린샷](./src/assets/E-03.png)

## 4. `E-04-directives.vue` 변경

### 변경 요약

* 기존 Options API의 `data()` 옵션을 제거하고 Vue 3의 `<script setup>` 구문을 도입함.
* `vue`로부터 `ref` 함수를 임포트함.
* `data()` 객체 내에 정의되었던 `isVisible`, `items`, `count`를 각각 `ref()`를 사용한 반응형 변수로 선언함.
* 템플릿 내의 디렉티브(`v-for`, `v-if`, `v-show`, `@click` 등)는 `ref` 변수와 바인딩되어 기존과 동일하게 동작함.
  ![E-04 스크린샷](./src/assets/E-04.png)

## 5. `E-05-components` (Parent/Child) 변경

### 변경 요약

* **ParentComponent:**
    * `<script setup>`을 도입함.
    * `data()`의 `parentMessage`를 `ref()`로 변경함.
    * `methods`의 `handleEvent` 함수를 `const` 선언 함수로 변경함.
    * `components` 등록 옵션을 제거함.
* **ChildComponent:**
    * `<script setup>`을 도입함.
    * `props` 배열 선언을 `defineProps()` 매크로로 변경함.
    * 템플릿의 `$emit`을 `defineEmits()`로 정의된 `emit` 함수 호출로 변경함.
    * (`no-undef` ESLint 오류를 우회하기 위해 `defineProps`와 `defineEmits`를 `vue`로부터 명시적으로 `import`함.)
    ![E-05 스크린샷](./src/assets/E-05.png)

## 6. `E-06-provide-inject` (Parent/Child1/Child2) 변경

### 변경 요약

* **ParentComponent:**
    * `<script setup>`을 도입함.
    * `provide` 옵션을 `vue`에서 임포트한 `provide()` 함수 호출로 대체함.
    * `components` 등록 옵션을 제거함.
* **ChildComponent1 / ChildComponent2:**
    * `<script setup>`을 도입함.
    * `inject` 옵션을 `vue`에서 임포트한 `inject()` 함수 호출로 대체함.
    * `<style scoped>`가 정상 동작하도록 템플릿을 단일 루트 `<div>` 요소로 래핑함.
* **ChildComponent1:**
    * `components` 등록 옵션을 제거함.
![E-06 스크린샷](./src/assets/E-06.png)

## 7. `E-07-Options-API.vue` 변경 (E-08, E-09와 동일한 결과)

### 변경 요약

* Vue 2의 Options API (`data`, `methods`, `computed` 등)를 Vue 3의 `<script setup>` 구문으로 마이그레이션함.
* `props` 옵션을 `defineProps()` 매크로로 변경함.
* `data` 속성을 `ref()`로 변경함.
* `computed` 옵션을 `computed()` 함수로 변경함.
* `methods` 옵션을 `const` 선언 함수로 변경함.
* `watch` 옵션을 `watch()` 함수로 변경함.
* 라이프사이클 훅을 `on...()` 함수로 대체함.
  ![E-07 스크린샷](./src/assets/E-07.png)

## 8. `E-08-composition-api.vue`

* **수정하지 않음.**
* 해당 파일은 이미 `setup()` 함수를 사용하는 유효한 Vue 3 Composition API 스타일.

## 9. `E-09-composition-API2.vue`

* **수정하지 않음.**
* 해당 파일은 이미 `<script setup>` 구문을 사용하는 유효한 Vue 3 Composition API 스타일.

## 10. `E-10-ref.vue` 변경 (Standard `setup()` → `<script setup>`)

### 변경 요약

* 기존 표준 `setup()` 함수 방식에서 `<script setup>` 구문으로 스타일을 변경함.
* `setup()` 함수 래퍼 및 `return` 문을 제거하여 코드를 간소화함.
  ![E-10 스크린샷](./src/assets/E-10.png)

## 11. `E-11-reactive.vue` 변경 (Standard `setup()` → `<script setup>`)

### 변경 요약

* 표준 `setup()` 함수 방식에서 `<script setup>` 구문으로 스타일을 변경함.
* `setup()` 함수 래퍼 및 `return` 문을 제거함.
  ![E-11 스크린샷](./src/assets/E-11.png)

## 12. `E-12-ref-component.vue` 변경 (Standard `setup()` → `<script setup>`)

### 변경 요약

* 표준 `setup()` 함수 방식에서 `<script setup>` 구문으로 스타일을 변경함.
* 템플릿의 `ref` 속성과 동일한 이름의 변수(`inputField`)가 자동으로 바인딩되도록 수정함.
* `setup()` 함수 래퍼 및 `return` 문을 제거함.
  ![E-12 스크린샷](./src/assets/E-12.png)