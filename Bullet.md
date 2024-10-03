총알이 생성될 시점의 Player의 위치를 바라보게 한다.  
```
void Awake()
{
    target = GameObject.Find("Player");
}

// Start is called before the first frame update
void Start()
{
    transform.LookAt(target.transform.position);
}
``` 

바닥에 ray를 쏴 이동을 하며 화면을 벗어나 Ground를 만나면 오브젝트를 파괴한다.  
```
public void GroundCheck()
{
    RaycastHit raycastHit;

    if (Physics.Raycast(transform.position, Vector3.down, out raycastHit, distance))
    {
        if (raycastHit.collider.CompareTag("Ground"))
        {
            Destroy(gameObject);
        }
    }
}
```

생성될 시점의 Player의 위치로 직선 이동을 한다.
```
void Update()
{
    GroundCheck();
    // TransformDirection : 로컬공간에서의 벡터를  월드공간에서의 벡터로 바꿔주는 함수
    transform.position += transform.TransformDirection(Vector3.forward) * speed * Time.deltaTime;
}
```

Player와 충돌 시 게임을 끝낸다.  
```
    private void OnTriggerEnter(Collider other)
    {
        if (other.CompareTag("Player"))
        {
#if UNITY_EDITOR
            UnityEditor.EditorApplication.isPlaying = false;
#else
            Application.Quit(); // 어플리케이션 종료
#endif
        }
    }
```