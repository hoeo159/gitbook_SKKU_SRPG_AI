# 타일 만들기

&#x20;SRPG 장르에서 x, y좌표로 이루어진 유클리드 좌표계에서 정사각형 cell로 구분하는 것을 grid map이라고 한다. SRPG에서 기초 근간이 되기 때문에 이런 grid map을 채워주는 타일을 잘 만드는게 중요하다. tile의 역할은 간단하게 다음과 같다.

* 클릭한 칸이 어디인지
* 이동 가능한 칸인지
* 이미 누가 서 있는지
* 그 칸에 어떤 이벤트들이 있는지

&#x20;따라서 우리는 타일 하나를 GameObject로 만들어서 상호작용을 잘 만들어줄 필요가 있다.

&#x20;추가적으로 마우스로 클릭해야 하기 때문에 [Raycast](https://app.gitbook.com/s/vNjHi0f3EnJe0t9ExXPW/undefined-3/raycast)와 하이라이트 효과, 행동 로그를 수집하기 위한 여러가지 설계를 생각하고 만들면 좋다. 우리는 기본적으로 타일 하나를 prefab으로 만들고 GridManager를 만들어서 이를 복붙하는 식으로 맵을 만들 예정이다. 나중에 복잡한 맵을 만들 때는 어떻게 만드는 지 모르겠다. 그냥 다 grid 박아놓고 특정 구역은 비활성화해서 지우나?? 어쨌든 그렇게 해서 만든 코드들은 다음과 같다.

## Tile GameObject 만들기

```
public class Tile : MonoBehaviour
{
    [field : SerializeField] private Vector2Int Coord { get; set; }
    [SerializeField] private GameObject highlight;

    public bool Walkable { get; set; } = true;
    public bool Occupied { get; set; } = false;

    public void Init(Vector2Int coord)
    {
        Coord = coord;
        name = $"Tile_({Coord.x}_{Coord.y})";
        SetHighlight(false);
        
    }

    public void SetHighlight(bool isHighlight)
    {
        if(highlight != null)
        {
            highlight.SetActive(isHighlight);
        }
    }
}
```

&#x20;이름을 수정하는 이유는 (1), (2), .. 이렇게 나오는 것보다 여러모로 편할 것 같아서...

<figure><img src="../.gitbook/assets/image (4).png" alt=""><figcaption><p>다 만들고 play 할 때 타일 배치</p></figcaption></figure>

## GridManager 만들기

&#x20;Tile 오브젝트 하나 만들고 prefab으로 저장했으면 이제 이걸 배치해야한다. GridManager는 이러한 tile prefab을 inspector 창에 받아서 배치하는 역할을 한다.

```
public class GridManager : MonoBehaviour
{
    [Header("Grid Settings")]
    [SerializeField] private int width = 12;
    [SerializeField] private int height = 12;
    [SerializeField] private float tileSize = 1.0f;

    [Header("Prefabs and Parents")]
    [SerializeField] private Tile tilePrefab;
    [SerializeField] private Transform tileParent;

    private Tile[,] tiles;

    private void Awake()
    {
        GenerateTiles();
    }

    void GenerateTiles()
    {
        if(tilePrefab == null)
            return;
        if(tileParent == null)
            tileParent = this.transform;

        ClearChildren(tileParent);

        tiles = new Tile[width, height];
        for(int y = 0; y < height; y++)
        {
            for(int x = 0; x < width; x++)
            {
                // GridRoot local position
                Vector3 localPos = new Vector3(x * tileSize, 0, y * tileSize);
                
                Tile curTile = Instantiate(tilePrefab, tileParent);
                curTile.transform.localPosition = localPos;
                curTile.Init(new Vector2Int(x, y));
                tiles[x, y] = curTile;
            }
        }
    }

    void ClearChildren(Transform parent)
    {
        for (int i = parent.childCount - 1; i >= 0; i--)
        {
            GameObject curGameObject = parent.GetChild(i).gameObject;
#if UNITY_EDITOR
            if (!Application.isPlaying) DestroyImmediate(curGameObject);
            else Destroy(curGameObject);
#else
            Destroy(curGameObject);
#endif
        }
    }
}
```

&#x20;큰 문제는 없고 prefab이나 parent가 없으면 받아야 하고 tile들 만약 있으면 초기화해서 gird의 width, height에 맞춰서 for문 돌면서 `Instatiate`를 통해 prefab을 만드는 것이 끝이다. 모두 완성하고 잘 맞췄다면 다음과 같이 보인다. 씬에서 저렇게 보이지 게임 뷰에서는 아직 테두리 없이 넓은 직사각형으로 보인다.

<figure><img src="../.gitbook/assets/image (5).png" alt=""><figcaption><p>실행 시 씬 화면</p></figcaption></figure>
