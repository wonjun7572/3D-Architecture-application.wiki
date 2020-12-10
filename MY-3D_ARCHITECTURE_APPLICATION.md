3D게임아키텍처응용

# 5주차
# 기초 구조 실습

## 구조

### FileManager
파일 로딩 전용 객체를 통한 텍스쳐 및 obj 파일 로딩 담당한다.
로딩된 데이터는 Object를 통해 관리된다.

### Object
로딩된 파일 정보를 관리한다.

### Renderer
Object의 정보를 이용하여 화면에 출력하는 기능을 담당한다.

## 의사코드

```c++
int main()
{
	파일매니저 객체 생성
	오브젝트객체 cube 생성
	오브젝트객체 human 생성
	오브젝트 cube 객체에 파일매니저를 통해 로딩된 obj 파일 등의 정보 설정
	오브젝트 human 객체에 파일매니저를 통해 로딩된 obj 파일 등의 정보 설정

	렌더러 객체 생성

	반복
		렌더러 객체를 통해 cube draw
		렌더러 객체를 통해 human draw	
}
```

좌표설정이 가능하도록 구현(카메라 시점, 오브젝트 위치, 객체들마다 별도로.)

## 내가 작성한 코드

```c++
int main()
{
  FileManager* filemgr = FileManager::instance(); //파일매니저 객체 생성

  RenderableObject* cube = new RenderableObject(); //오브젝트객체 cube 생성

  RenderableObject* human= new RenderableObject(); //오브젝트객체 human 생성

  filemgr->loadOBJ(		
		cube,					
                "cube.obj",			
		"uvtemplate.DDS",		
		"20161676_vs.shader",			
		"20161676_fs.shader"			
		); //오브젝트 cube 객체에 파일매니저를 통해 로딩된 obj 파일 등의 정보 설정

  filemgr->loadOBJ(		
		human,					
                "human.obj",			
		"uvtemplate.DDS",		
		"20161676_vs.shader",			
		"20161676_fs.shader"			
		); //오브젝트 human 객체에 파일매니저를 통해 로딩된 obj 파일 등의 정보 설정

 glm::mat4 ModelMatrix_Human = glm::mat4(1.0);	
 ModelMatrix_Human = glm::translate(ModelMatrix_Human, glm::vec3(3.0f, 0.0f, 0.0f)); //코드에선 Sphere로 했지만 여기선 Human으로 작성
 
 glm::mat4 ModelMatrix_Cube = glm::mat4(1.0);
 ModelMatrix_Cube = glm::translate(ModelMatrix_Cube, glm::vec3(0.0f, 3.0f, 0.0f)); 
 // 오브젝트 위치를 바꾸는 것 때문에 작성했던 코드 Main문에서 왜 사용했을까 바보같은 생각이었던 것 같다.

 While(true)
{
 renderer->render(sphere, ModelMatrix_Human);			
 renderer->render(cube, ModelMatrix_Cube);
}
 
 ...
}
```