# 어떻게 시작해야할까??

&#x20;SRPG를 만든다고 해서 플레이어를 만들고 NPC, grid map 등을 만드는 것이 아니라 우리는 USA를 위해 모든 씬마다 플레이어의 어떤 행동들을 수집할 필요가 있다. 따라서 우리는 전체적인 씬 구조, 플레이어 상태 관리, 씬 전환 파이프라인 등을 만들어야 한다.

&#x20;씬은 총 3가지를 만들었다.

* Boot : 초기화 init 전용과 GameManager를 만드는 곳
* Hub : 거점 (UI로 State 체크 및 Expedition 연결)
* Expedition : 탐험 (탐험 및 복귀)

&#x20;Build Profiles에서는 빌드 실행 시에 Boot가 첫 씬이 되도록 해야한다.

<figure><img src="../.gitbook/assets/image.png" alt=""><figcaption><p>Build Setting</p></figcaption></figure>

&#x20;이후 목적에 맞게 하나씩 만들고 테스트한다.
