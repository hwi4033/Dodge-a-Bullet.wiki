Rigidbody로 움직임을 구현한다.  
```
public void OnMove()
{
    Vector3 direction = Vector3.zero;

    direction.x = Input.GetAxisRaw("Horizontal");
    direction.z = Input.GetAxisRaw("Vertical");

    if (direction !=  Vector3.zero)
    {
        rigidBody.MovePosition(transform.position + direction * speed * Time.deltaTime);
    }
}
```

물리 연산이 적용된 오브젝트를 효과적으로 움직이기 위해 FixedUpdate 내에서 OnMove함수를 호출한다.
```
private void FixedUpdate()
{
    OnMove();
}
```

![스크린샷(2)](https://github.com/user-attachments/assets/05ca2c3f-2493-4f47-9ca2-8390043bb695)


