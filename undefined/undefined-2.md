# 씬 연결하기

&#x20;세 가지 씬 Boot, Hub, Expedition 중 Boot를 만들었다. 사실 Boot 씬은 처음에만 딱 실행되고 이제 볼 일이 없긴 하다. 따라서 만든 `GameState`를 다루고 확인하고 씬 전환을 테스트할 곳이 필요하다. [이전](undefined-1.md) 과정에서 `GameManager`에 `LoadScene`을 만든 곳이 보이는데 이번엔 직접 써서 씬 전환을 구현해야 한다. GameManager가 Awake할 때 gameManager라는 오브젝트를 만들었기 때문에 다른 곳에서 `GameManager.gameManager.LoadScene(string sceneName)`을 쓰면 된다.

#### Boot에서 Hub로 가기

&#x20;Boot 씬에서 BootLoader라는 오브젝트를 만들었고 관련 스크립트도 만들었다.&#x20;

```
public class BootLoader : MonoBehaviour
{
    [SerializeField] private string initSceneName = "Hub";

    void Start()
    {
        GameManager.gameManager.LoadScene(initSceneName);
    }
}
```

#### UI 버튼 연결

&#x20;Hub의 Canvas는 다음과 같다. day나 gold는 GameState에서 추가했다.

<figure><img src="../.gitbook/assets/image (3).png" alt=""><figcaption><p>Hub Canvas</p></figcaption></figure>

&#x20;이후 Expedition마다 day가 1씩 증가하는 것을 확인하고 Reset으로 초기화하는 것을 목적으로 한다. UI를 다루는 코드는 다음과 같이 만들어서 GameObject 아무거나 만들고 추가해주면 된다.

```
public class HubUI : MonoBehaviour
{
    [SerializeField] private TMP_Text dayText;
    [SerializeField] private TMP_Text goldText;

    void Start()
    {
        Debug.Log("[HubUI Start]HubUI Start");
        Refresh();
    }

    public void Refresh()
    {
        var state = GameManager.gameManager.state;
        dayText.text = $"Day {state.day}";
        goldText.text = $"Gold : {state.gold}";
    }

    public void OnClick_GoToExpedition()
    {
        GameManager.gameManager.state.ClearExpeditionState();
        GameManager.gameManager.LoadScene("Expedition");
    }

    public void OnClick_ResetRun()
    {
        GameManager.gameManager.ResetGameStateSO();
        Refresh();
    }
}
```

&#x20;이후 inspector 창에는 `dayText`와 `goldText`에 Canvas에 만든 TMP 두 개 넣어주고 버튼에는 OnClick에 넣어주면 된다. 코드의 OnClick에 public을 빼거나 private로 가면 보이지 않으니 주의해야 한다.

&#x20;Expedition에서 Hub로 가는 코드는 아직 뭐 만든 게 없어서 다음과 같다.

```
public class ExpeditionReturnUI : MonoBehaviour
{
    public void OnClick_GoToHub()
    {
        GameManager.gameManager.state.day += 1;
        GameManager.gameManager.LoadScene("Hub");
    }
}
```

&#x20;이후 테스트를 통해 GameState 변화나 씬 전환이 잘 되는지 확인한다. Boot 말고 다른 곳에서 실행할 때 GameManager.gameManager가 생성되지 않음에 주의한다.
