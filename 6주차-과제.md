# 클래스 구조 추가

## 1. 공통적으로 사용되는 함수들의 인터페이스화

공통적으로 사용되는 함수들이 있을 수 있음.

같은 기능을 수행하는 함수들의 이름이 달라지지 않을 수 있도록 억제하는 효과.

C++에서는 인터페이스를 문법적으로 지원하지 않으므로, 추상 클래스를 상속하는 방법을 사용한다.

```cpp
class ICleanUp
{
public :
	virtual void shutDown() = 0;
};

class Object : public ICleanUp
{
public :
	virtual void shutDown() override
	{
		//  Object 정리 코드.
	}
};

class Renderer: public ICleanUp
{
public :
	virtual void shutDown() override
	{
		// renderer 정리 코드.
	}
};
```

## 2. 기능 구분을 위한 상속

## 예시 - 화면에 그려지지 않는 Object 기능 추가.

현재의 구조에서 Object는 무조건 화면에 보여진다고 가정됨.

화면에 보여지지 않을 수 있는 Object를 효과적으로 만들 수 없는 구조.

그려지는 Object, 그려지지 않는 Object는 상속 관계를 추가하여 효과적으로 구현이 가능.