PadManager 오브젝트가 바라보는 방향의 연장선에 LaunchingPad를 위치시키도록 회전값을 랜덤으로 받아준다.  

```
public void RandomRotate()
{
    int rotate = Random.Range(0, 361);

    transform.Rotate(Vector3.up, rotate);

    Debug.Log(rotate);
}
```

게임이 시작되는 순간부터 반복적으로 회전값을 변경시킨다.  

```
void Start()
{
    InvokeRepeating("RandomRotate", 3, 1);
}
```