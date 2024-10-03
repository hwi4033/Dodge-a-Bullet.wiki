PadManager의 자식 오브젝트로서 부모 오브젝트의 회전값이 바뀌면 LaunchingPad의 위치값도 자동으로 바뀐다.  

총알을 생성해내는 함수를 작성한다.  
```
public void CreateBullet()
{
    GameObject bullet = Instantiate(prefab, transform.position, Quaternion.identity);
}
```

부모의 회전값이 변할 때마다 총알을 생성한다.
```
void Update()
{
    if (transform.parent.rotation.y != parentRotate)
    {
        CreateBullet();
    
        parentRotate = transform.parent.rotation.y;
    }
}
```