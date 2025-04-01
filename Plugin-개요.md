<html>
<body>
<!--StartFragment--><h2 data-start="162" data-end="190" class="">🎯 언리얼 플러그인으로 시스템 만들기: 개요</h2>
<h3 data-start="192" data-end="210" class="">✅ 왜 플러그인으로 뺄까?</h3>
<ul data-start="211" data-end="305">
<li data-start="211" data-end="240" class="">
<p data-start="213" data-end="240" class=""><strong data-start="213" data-end="227">게임 로직을 모듈화</strong>해서 깔끔하게 분리 가능</p>
</li>
<li data-start="241" data-end="264" class="">
<p data-start="243" data-end="264" class="">다른 프로젝트에서도 <strong data-start="254" data-end="264">재사용 가능</strong></p>
</li>
<li data-start="265" data-end="289" class="">
<p data-start="267" data-end="289" class="">팀 작업 시 <strong data-start="274" data-end="289">역할 분담/관리 쉬움</strong></p>
</li>
<li data-start="290" data-end="305" class="">
<p data-start="292" data-end="305" class="">컴파일 속도 최적화 가능</p>
</li>
</ul>
<hr data-start="307" data-end="310" class="">
<h2 data-start="312" data-end="331" class="">🧱 플러그인 구성 구조 예시</h2>
<pre class="!overflow-visible" data-start="333" data-end="773"><div class="contain-inline-size rounded-md border-[0.5px] border-token-border-medium relative bg-token-sidebar-surface-primary"><div class="flex items-center text-token-text-secondary px-4 py-2 text-xs font-sans justify-between h-9 bg-token-sidebar-surface-primary dark:bg-token-main-surface-secondary select-none rounded-t-[5px]">vbnet</div><div class="sticky top-9"><div class="absolute bottom-0 right-0 flex h-9 items-center pr-2"><div class="flex items-center rounded bg-token-sidebar-surface-primary px-2 font-sans text-xs text-token-text-secondary dark:bg-token-main-surface-secondary"><span class="" data-state="closed"><button class="flex gap-1 items-center select-none px-4 py-1" aria-label="복사"><svg width="24" height="24" viewBox="0 0 24 24" fill="none" xmlns="http://www.w3.org/2000/svg" class="icon-xs"><path fill-rule="evenodd" clip-rule="evenodd" d="M7 5C7 3.34315 8.34315 2 10 2H19C20.6569 2 22 3.34315 22 5V14C22 15.6569 20.6569 17 19 17H17V19C17 20.6569 15.6569 22 14 22H5C3.34315 22 2 20.6569 2 19V10C2 8.34315 3.34315 7 5 7H7V5ZM9 7H14C15.6569 7 17 8.34315 17 10V15H19C19.5523 15 20 14.5523 20 14V5C20 4.44772 19.5523 4 19 4H10C9.44772 4 9 4.44772 9 5V7ZM5 9C4.44772 9 4 9.44772 4 10V19C4 19.5523 4.44772 20 5 20H14C14.5523 20 15 19.5523 15 19V10C15 9.44772 14.5523 9 14 9H5Z" fill="currentColor"></path></svg>복사</button></span><span class="" data-state="closed"><button class="flex select-none items-center gap-1 px-4 py-1"><svg width="24" height="24" viewBox="0 0 24 24" fill="none" xmlns="http://www.w3.org/2000/svg" class="icon-xs"><path d="M2.5 5.5C4.3 5.2 5.2 4 5.5 2.5C5.8 4 6.7 5.2 8.5 5.5C6.7 5.8 5.8 7 5.5 8.5C5.2 7 4.3 5.8 2.5 5.5Z" fill="currentColor" stroke="currentColor" stroke-linecap="round" stroke-linejoin="round"></path><path d="M5.66282 16.5231L5.18413 19.3952C5.12203 19.7678 5.09098 19.9541 5.14876 20.0888C5.19933 20.2067 5.29328 20.3007 5.41118 20.3512C5.54589 20.409 5.73218 20.378 6.10476 20.3159L8.97693 19.8372C9.72813 19.712 10.1037 19.6494 10.4542 19.521C10.7652 19.407 11.0608 19.2549 11.3343 19.068C11.6425 18.8575 11.9118 18.5882 12.4503 18.0497L20 10.5C21.3807 9.11929 21.3807 6.88071 20 5.5C18.6193 4.11929 16.3807 4.11929 15 5.5L7.45026 13.0497C6.91175 13.5882 6.6425 13.8575 6.43197 14.1657C6.24513 14.4392 6.09299 14.7348 5.97903 15.0458C5.85062 15.3963 5.78802 15.7719 5.66282 16.5231Z" stroke="currentColor" stroke-width="2" stroke-linecap="round" stroke-linejoin="round"></path><path d="M14.5 7L18.5 11" stroke="currentColor" stroke-width="2" stroke-linecap="round" stroke-linejoin="round"></path></svg>편집</button></span></div></div></div><div class="overflow-y-auto p-4" dir="ltr"><code class="!whitespace-pre"><span><span>ExampleGame/
└── Plugins/
    └── ExampleInteractionSystem/
        ├── ExampleInteractionSystem.uplugin
        ├── Source/
        │   └── ExampleInteractionSystem/
        │       ├── ExampleInteractionSystem.Build.cs
        │       ├── </span><span><span class="hljs-keyword">Public</span></span><span>/
        │       │   └── ExampleInteractionSystem.h
        │       └── </span><span><span class="hljs-keyword">Private</span></span><span>/
        │           └── ExampleInteractionSystem.cpp
        └── Resources/
            └── Icon128.png
</span></span></code></div></div></pre>
<hr data-start="775" data-end="778" class="">
<h2 data-start="780" data-end="797" class="">📂 플러그인 만들기 단계</h2>
<ol data-start="799" data-end="1362">
<li data-start="799" data-end="925" class="">
<p data-start="802" data-end="814" class=""><strong data-start="802" data-end="814">에디터에서 생성</strong></p>
<ul data-start="818" data-end="925">
<li data-start="818" data-end="861" class="">
<p data-start="820" data-end="861" class="">메뉴: <code data-start="824" data-end="861">Edit → Plugins → New Plugin → Blank</code></p>
</li>
<li data-start="865" data-end="925" class="">
<p data-start="867" data-end="925" class="">이름 예시: <code data-start="874" data-end="900">ExampleInteractionSystem</code>, <code data-start="902" data-end="923">ExamplePuzzleSystem</code> 등</p>
</li>
</ul>
</li>
<li data-start="927" data-end="1111" class="">
<p data-start="930" data-end="942" class=""><strong data-start="930" data-end="942">모듈 구조 정의</strong></p>
<ul data-start="946" data-end="1111">
<li data-start="946" data-end="1111" class="">
<p data-start="948" data-end="971" class=""><code data-start="948" data-end="958">Build.cs</code> 파일에서 종속성 설정:</p>
<pre class="!overflow-visible" data-start="977" data-end="1111"><div class="contain-inline-size rounded-md border-[0.5px] border-token-border-medium relative bg-token-sidebar-surface-primary"><div class="flex items-center text-token-text-secondary px-4 py-2 text-xs font-sans justify-between h-9 bg-token-sidebar-surface-primary dark:bg-token-main-surface-secondary select-none rounded-t-[5px]">csharp</div><div class="sticky top-9"><div class="absolute bottom-0 right-0 flex h-9 items-center pr-2"><div class="flex items-center rounded bg-token-sidebar-surface-primary px-2 font-sans text-xs text-token-text-secondary dark:bg-token-main-surface-secondary"><span class="" data-state="closed"><button class="flex gap-1 items-center select-none px-4 py-1" aria-label="복사"><svg width="24" height="24" viewBox="0 0 24 24" fill="none" xmlns="http://www.w3.org/2000/svg" class="icon-xs"><path fill-rule="evenodd" clip-rule="evenodd" d="M7 5C7 3.34315 8.34315 2 10 2H19C20.6569 2 22 3.34315 22 5V14C22 15.6569 20.6569 17 19 17H17V19C17 20.6569 15.6569 22 14 22H5C3.34315 22 2 20.6569 2 19V10C2 8.34315 3.34315 7 5 7H7V5ZM9 7H14C15.6569 7 17 8.34315 17 10V15H19C19.5523 15 20 14.5523 20 14V5C20 4.44772 19.5523 4 19 4H10C9.44772 4 9 4.44772 9 5V7ZM5 9C4.44772 9 4 9.44772 4 10V19C4 19.5523 4.44772 20 5 20H14C14.5523 20 15 19.5523 15 19V10C15 9.44772 14.5523 9 14 9H5Z" fill="currentColor"></path></svg>복사</button></span><span class="" data-state="closed"><button class="flex select-none items-center gap-1 px-4 py-1"><svg width="24" height="24" viewBox="0 0 24 24" fill="none" xmlns="http://www.w3.org/2000/svg" class="icon-xs"><path d="M2.5 5.5C4.3 5.2 5.2 4 5.5 2.5C5.8 4 6.7 5.2 8.5 5.5C6.7 5.8 5.8 7 5.5 8.5C5.2 7 4.3 5.8 2.5 5.5Z" fill="currentColor" stroke="currentColor" stroke-linecap="round" stroke-linejoin="round"></path><path d="M5.66282 16.5231L5.18413 19.3952C5.12203 19.7678 5.09098 19.9541 5.14876 20.0888C5.19933 20.2067 5.29328 20.3007 5.41118 20.3512C5.54589 20.409 5.73218 20.378 6.10476 20.3159L8.97693 19.8372C9.72813 19.712 10.1037 19.6494 10.4542 19.521C10.7652 19.407 11.0608 19.2549 11.3343 19.068C11.6425 18.8575 11.9118 18.5882 12.4503 18.0497L20 10.5C21.3807 9.11929 21.3807 6.88071 20 5.5C18.6193 4.11929 16.3807 4.11929 15 5.5L7.45026 13.0497C6.91175 13.5882 6.6425 13.8575 6.43197 14.1657C6.24513 14.4392 6.09299 14.7348 5.97903 15.0458C5.85062 15.3963 5.78802 15.7719 5.66282 16.5231Z" stroke="currentColor" stroke-width="2" stroke-linecap="round" stroke-linejoin="round"></path><path d="M14.5 7L18.5 11" stroke="currentColor" stroke-width="2" stroke-linecap="round" stroke-linejoin="round"></path></svg>편집</button></span></div></div></div><div class="overflow-y-auto p-4" dir="ltr"><code class="!whitespace-pre language-csharp"><span><span>PublicDependencyModuleNames.AddRange(
    </span><span><span class="hljs-keyword">new</span></span><span> </span><span><span class="hljs-built_in">string</span></span><span>[] { </span><span><span class="hljs-string">"Core"</span></span><span>, </span><span><span class="hljs-string">"CoreUObject"</span></span><span>, </span><span><span class="hljs-string">"Engine"</span></span><span>, </span><span><span class="hljs-string">"InputCore"</span></span><span> });
</span></span></code></div></div></pre>
</li>
</ul>
</li>
<li data-start="1113" data-end="1236" class="">
<p data-start="1116" data-end="1127" class=""><strong data-start="1116" data-end="1127">코드 구성 팁</strong></p>
<ul data-start="1131" data-end="1236">
<li data-start="1131" data-end="1172" class="">
<p data-start="1133" data-end="1172" class=""><code data-start="1133" data-end="1141">Public</code>: 외부에서 접근할 API, 인터페이스, 데이터 구조 등</p>
</li>
<li data-start="1176" data-end="1206" class="">
<p data-start="1178" data-end="1206" class=""><code data-start="1178" data-end="1187">Private</code>: 내부 구현 로직, 헬퍼 함수 등</p>
</li>
<li data-start="1210" data-end="1236" class="">
<p data-start="1212" data-end="1236" class="">네임스페이스로 정리하면 충돌 줄일 수 있어요</p>
</li>
</ul>
</li>
<li data-start="1238" data-end="1362" class="">
<p data-start="1241" data-end="1253" class=""><strong data-start="1241" data-end="1253">플러그인 활성화</strong></p>
<ul data-start="1257" data-end="1362">
<li data-start="1257" data-end="1287" class="">
<p data-start="1259" data-end="1287" class=""><code data-start="1259" data-end="1270">*.uplugin</code>에 <code data-start="1272" data-end="1281">Modules</code> 항목 확인</p>
</li>
<li data-start="1291" data-end="1362" class="">
<p data-start="1293" data-end="1362" class=""><code data-start="1293" data-end="1317">EnabledByDefault: true</code>, <code data-start="1319" data-end="1342">LoadingPhase: Default</code> or <code data-start="1346" data-end="1362">PostEngineInit</code></p>
</li>
</ul>
</li>
</ol>
<hr data-start="1364" data-end="1367" class="">
<h2 data-start="1369" data-end="1412" class="">📃 <code data-start="1375" data-end="1409">ExampleInteractionSystem.uplugin</code> 예시</h2>
<pre class="!overflow-visible" data-start="1414" data-end="1805"><div class="contain-inline-size rounded-md border-[0.5px] border-token-border-medium relative bg-token-sidebar-surface-primary"><div class="flex items-center text-token-text-secondary px-4 py-2 text-xs font-sans justify-between h-9 bg-token-sidebar-surface-primary dark:bg-token-main-surface-secondary select-none rounded-t-[5px]">json</div><div class="sticky top-9"><div class="absolute bottom-0 right-0 flex h-9 items-center pr-2"><div class="flex items-center rounded bg-token-sidebar-surface-primary px-2 font-sans text-xs text-token-text-secondary dark:bg-token-main-surface-secondary"><span class="" data-state="closed"><button class="flex gap-1 items-center select-none px-4 py-1" aria-label="복사"><svg width="24" height="24" viewBox="0 0 24 24" fill="none" xmlns="http://www.w3.org/2000/svg" class="icon-xs"><path fill-rule="evenodd" clip-rule="evenodd" d="M7 5C7 3.34315 8.34315 2 10 2H19C20.6569 2 22 3.34315 22 5V14C22 15.6569 20.6569 17 19 17H17V19C17 20.6569 15.6569 22 14 22H5C3.34315 22 2 20.6569 2 19V10C2 8.34315 3.34315 7 5 7H7V5ZM9 7H14C15.6569 7 17 8.34315 17 10V15H19C19.5523 15 20 14.5523 20 14V5C20 4.44772 19.5523 4 19 4H10C9.44772 4 9 4.44772 9 5V7ZM5 9C4.44772 9 4 9.44772 4 10V19C4 19.5523 4.44772 20 5 20H14C14.5523 20 15 19.5523 15 19V10C15 9.44772 14.5523 9 14 9H5Z" fill="currentColor"></path></svg>복사</button></span><span class="" data-state="closed"><button class="flex select-none items-center gap-1 px-4 py-1"><svg width="24" height="24" viewBox="0 0 24 24" fill="none" xmlns="http://www.w3.org/2000/svg" class="icon-xs"><path d="M2.5 5.5C4.3 5.2 5.2 4 5.5 2.5C5.8 4 6.7 5.2 8.5 5.5C6.7 5.8 5.8 7 5.5 8.5C5.2 7 4.3 5.8 2.5 5.5Z" fill="currentColor" stroke="currentColor" stroke-linecap="round" stroke-linejoin="round"></path><path d="M5.66282 16.5231L5.18413 19.3952C5.12203 19.7678 5.09098 19.9541 5.14876 20.0888C5.19933 20.2067 5.29328 20.3007 5.41118 20.3512C5.54589 20.409 5.73218 20.378 6.10476 20.3159L8.97693 19.8372C9.72813 19.712 10.1037 19.6494 10.4542 19.521C10.7652 19.407 11.0608 19.2549 11.3343 19.068C11.6425 18.8575 11.9118 18.5882 12.4503 18.0497L20 10.5C21.3807 9.11929 21.3807 6.88071 20 5.5C18.6193 4.11929 16.3807 4.11929 15 5.5L7.45026 13.0497C6.91175 13.5882 6.6425 13.8575 6.43197 14.1657C6.24513 14.4392 6.09299 14.7348 5.97903 15.0458C5.85062 15.3963 5.78802 15.7719 5.66282 16.5231Z" stroke="currentColor" stroke-width="2" stroke-linecap="round" stroke-linejoin="round"></path><path d="M14.5 7L18.5 11" stroke="currentColor" stroke-width="2" stroke-linecap="round" stroke-linejoin="round"></path></svg>편집</button></span></div></div></div><div class="overflow-y-auto p-4" dir="ltr"><code class="!whitespace-pre language-json"><span><span><span class="hljs-punctuation">{</span></span><span>
  </span><span><span class="hljs-attr">"FileVersion"</span></span><span><span class="hljs-punctuation">:</span></span><span> </span><span><span class="hljs-number">3</span></span><span><span class="hljs-punctuation">,</span></span><span>
  </span><span><span class="hljs-attr">"Version"</span></span><span><span class="hljs-punctuation">:</span></span><span> </span><span><span class="hljs-number">1</span></span><span><span class="hljs-punctuation">,</span></span><span>
  </span><span><span class="hljs-attr">"VersionName"</span></span><span><span class="hljs-punctuation">:</span></span><span> </span><span><span class="hljs-string">"1.0"</span></span><span><span class="hljs-punctuation">,</span></span><span>
  </span><span><span class="hljs-attr">"FriendlyName"</span></span><span><span class="hljs-punctuation">:</span></span><span> </span><span><span class="hljs-string">"Example Interaction System"</span></span><span><span class="hljs-punctuation">,</span></span><span>
  </span><span><span class="hljs-attr">"Description"</span></span><span><span class="hljs-punctuation">:</span></span><span> </span><span><span class="hljs-string">"A modular interaction system for the ExampleGame project."</span></span><span><span class="hljs-punctuation">,</span></span><span>
  </span><span><span class="hljs-attr">"Category"</span></span><span><span class="hljs-punctuation">:</span></span><span> </span><span><span class="hljs-string">"Gameplay"</span></span><span><span class="hljs-punctuation">,</span></span><span>
  </span><span><span class="hljs-attr">"CreatedBy"</span></span><span><span class="hljs-punctuation">:</span></span><span> </span><span><span class="hljs-string">"ExampleGameTeam"</span></span><span><span class="hljs-punctuation">,</span></span><span>
  </span><span><span class="hljs-attr">"Modules"</span></span><span><span class="hljs-punctuation">:</span></span><span> </span><span><span class="hljs-punctuation">[</span></span><span>
    </span><span><span class="hljs-punctuation">{</span></span><span>
      </span><span><span class="hljs-attr">"Name"</span></span><span><span class="hljs-punctuation">:</span></span><span> </span><span><span class="hljs-string">"ExampleInteractionSystem"</span></span><span><span class="hljs-punctuation">,</span></span><span>
      </span><span><span class="hljs-attr">"Type"</span></span><span><span class="hljs-punctuation">:</span></span><span> </span><span><span class="hljs-string">"Runtime"</span></span><span><span class="hljs-punctuation">,</span></span><span>
      </span><span><span class="hljs-attr">"LoadingPhase"</span></span><span><span class="hljs-punctuation">:</span></span><span> </span><span><span class="hljs-string">"Default"</span></span><span>
    </span><span><span class="hljs-punctuation">}</span></span><span>
  </span><span><span class="hljs-punctuation">]</span></span><span>
</span><span><span class="hljs-punctuation">}</span></span><span>
</span></span></code></div></div></pre>
<hr data-start="1807" data-end="1810" class="">
<h2 data-start="1812" data-end="1831" class="">🧩 플러그인 분리 기준 추천</h2>
<div class="overflow-x-auto contain-inline-size">
시스템 이름 | 기능 설명 | 추천 여부
-- | -- | --
ExampleInteractionSystem | 상호작용 로직 (버튼, NPC, 아이템 등) | ✅
ExamplePuzzleSystem | 퍼즐 룰, 기믹 연결 구조 | ✅
ExampleDialogueSystem | 대화 UI, 텍스트 노드, 선택지 등 | ✅
ExampleMultiplayerCore | 네트워크/세션/플레이어 동기화 | ✅
ExampleVFXKit | 특수 이펙트/포스트프로세스 전용 도구 | ❕ 선택적

</div>
<hr data-start="2399" data-end="2402" class="">
<h2 data-start="2404" data-end="2413" class="">✨ 개발 팁</h2>
<ul data-start="2415" data-end="2559">
<li data-start="2415" data-end="2454" class="">
<p data-start="2417" data-end="2454" class="">각 시스템마다 <strong data-start="2425" data-end="2438">README.md</strong> 파일로 설명 정리해두면 최고</p>
</li>
<li data-start="2455" data-end="2508" class="">
<p data-start="2457" data-end="2508" class="">블루프린트 함수 라이브러리(<code data-start="2472" data-end="2498">BlueprintFunctionLibrary</code>)로 유틸리티 제공</p>
</li>
<li data-start="2509" data-end="2559" class="">
<p data-start="2511" data-end="2559" class=""><code data-start="2511" data-end="2522">Developer</code> / <code data-start="2525" data-end="2533">Editor</code> 전용 기능은 <code data-start="2541" data-end="2555">Type: Editor</code>로 분리</p></li></ul><!--EndFragment-->
</body>
</html>