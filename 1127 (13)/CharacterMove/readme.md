# CharacterMove

풀과 모래로 구성된 필드를 만들고 경사를 설정한 후 캐릭터를 방향키와 점프키로 움직이는 예제 파일

다만, 캐릭터의 모델링이 핑크색으로 깨지고 방향키와 점프가 제대로 작동하지 않는 문제가 있었음

1. 모델링이 깨지는 문제
- 해결하기 위해 두가지 방법을 사용해봄
    1. Render Pipeline Converter > Material Shader Converter
    해결되지 않음

    2. Shader 드롭다운 
        Universal Render Pipeline > Lit
    색이 바뀌긴 했으나 원래 나와야하는 색으로 돌아오진 않음

2. 방향키와 점프키 조작이 안됨

코드에 문제가 있나 싶어 ai에게 물어봤으나 코드 자체에는 문제가 없다는 답변이 돌아옴
사용한 코드는 다음과 같음

    using UnityEngine;
    public class QueryChanController : MonoBehaviour
    {
        public float speed = 3.0f;
        public float jumpPower = 6.0f;
        private Vector3 direction;
        private CharacterController controller;
        private Animator anim;
        void Start()
        {
            controller = GetComponent<CharacterController>();
            anim = GetComponent<Animator>();
        }

        void Update()
        {
            float inputX = Input.GetAxis("Horizontal");
            float inputY = Input.GetAxis("Vertical");
            Vector3 inputDirection = new Vector3(inputX, 0, inputY);
            direction = Vector3.zero;
            if (inputDirection.magnitude > 0.1f)
            {
                transform.LookAt(transform.position + inputDirection);
                direction += transform.forward * speed;
                anim.SetFloat("Speed", direction.magnitude);
            }
            else
            {
                anim.SetFloat("Speed", 0);
            }
            if (Input.GetButton("Jump"))
            {
                anim.SetTrigger("Jump");
                direction.y += jumpPower;
            }
            controller.Move(direction * Time.deltaTime);
            direction.y += Physics.gravity.y * Time.deltaTime;
        }
    }