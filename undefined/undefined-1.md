# 상태 관리 시스템

&#x20;USA의 주요 목적 중 하나는 플레이어들의 행동들이 누적해서 새로운 이벤트나 NPC의 새로운 반응을 만드는 것이다. 따라서 이러한 것들을 적당히 수치화 해서 계속 측정하는 것이 중요하다. 일반적인 씬 변수로는 씬이 전환될 때마다 남기기 힘들기 때문에 이러한 것들은 씬에 존재하지 않으면서도 하나의 오브젝트로 만들고 스크립트로 또 건들 수 있어야 한다.

## GameState Scriptable Object

&#x20;게임의 데이터들을 수집하는 `GameState`라는 [Scriptable Object](https://app.gitbook.com/s/vNjHi0f3EnJe0t9ExXPW/undefined-3/scriptable-object)를 만들었다. 이렇게 하면 변수들을 마치 asset처럼 만들 수 있고 day, gold, hp, 각종 counters 등을 저장할 필드를 만들 수 있다. 코드는 다음과 같다.

```
using UnityEngine;

[CreateAssetMenu(fileName = "GameStateTemplate", menuName = "Scriptable Objects/GameState")]
public class GameStateSO : ScriptableObject
{
    [Header("Run State")]
    public int day = 1;
    public int gold = 0;

    [Header("Expedition State (temp log)")]
    public int KillCount = 0;

    public void ClearExpeditionState()
    {
        KillCount = 0;
    }
}
```

&#x20;변수들을 얼마든지 수정될 예정이기 때문에 구조에 주목하면 된다. `[Header()]` 부분은 가독성을 위한 제목이다.

## GameManager

&#x20;`GameManager`는 런타임 상태에서 계속 돌아가는 `DontDestroyOnLoad` 성격을 가진다. 따라서 위의 `GameState`를  잘 가져오고 관리할 수 있어야 한다.

```
using UnityEngine;
using UnityEngine.SceneManagement;
public class GameManager : MonoBehaviour
{
    public static GameManager gameManager { get; private set; }
    [SerializeField] private GameStateSO gameStateSO;

    public GameStateSO state { get; private set; }

    private void Awake()
    {
        if(gameManager != null)
        {
            Destroy(gameObject);
            return;
        }

        gameManager = this;
        DontDestroyOnLoad(gameObject);

        ResetGameStateSO();
    }

    public void ResetGameStateSO()
    {
        if(gameStateSO == null)
        {
            Debug.LogError("[GameManager] GameState not connected");
            return;
        }
        state = Instantiate(gameStateSO);
    }

    public void LoadScene(string sceneName)
    {
        SceneManager.LoadScene(sceneName);
    }
}
```

`public static GameManager gameManager { get; private set; }`는 읽고 쓰는 범위를 조절 할 수 있는 [property](https://app.gitbook.com/s/vNjHi0f3EnJe0t9ExXPW/undefined-2/property)이다. `[SerializeField] private GameStateSO gameStateSO;`는 property랑 비슷한데 unity editor에서 inspector 창에서 다룰 수 있는데 외부 코드에서는 건들 수 없게 만든 조절 범위나 대상이 다르다고 생각하면 된다.

<figure><img src="../.gitbook/assets/image (2).png" alt=""><figcaption><p>[SerializeField] private 사용 예시</p></figcaption></figure>

&#x20;이 코드에서는 `Awake`과정에서 gameManager를 생성하고 이 코드를 가진 오브젝트가 Destroy되지 않도록 설정한다. 그와 동시에 `state = Instantiate(gameStateSO);`를 받아서 편하게 런타임에서만 쓸 수 있게 만들었다. 씬 전환 코드는 간단하게 슥 보면 될 것 같다.
