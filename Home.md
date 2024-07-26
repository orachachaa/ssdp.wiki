Template pattern
 - 가변부를 가상함수로 분리

# 1일차 - 고정부와 가변부를 분리할 때 가변부를 관리하는 방법
교재 31 page ~
Edit2(template method) vs Edit3(Strategy)
Edit2
 - 핵심 : NumEdit가 "Edit 기능 + Validation 기능"을 모두 포함
 - 특징 #1. 실행시간에 validation 정책을 교체할 수 없다.
            NumEdit 클래스 자체가 정책 소유

Edit3
 - 특징 #1. Edit 기능과 Validation 기능이 별도의 클래스로 분리된 모델
        => e.set_validator(&v1);
        => e.set_validator(&v2);
 - 특징 #2. Edit 외에 다른 클래스도 Validation 정책 클래스 사용 가능

유연성, 재활용성에서는 Edit3이 좋습니다.
---------------------------------------------------------------------
그런데
```
Class Shape
{
public:
    void draw()
    {
        // ....
        draw_imp();
        // ....
    }
    virtual void draw_imp() = 0;
};
```
class Rect : public Shape
{
public:
    void draw_imp()
    {
        // 그림을 어떻게 그릴지 정책
        // 1. 이 정책은 Rect만 사용하면 된다. 다른 곳에서는 필요 없다.
        // 2. 이 정책은 실행시간에 변경될 필요도 없습니다.
        // 3. 그리고, 정책을 담은 이 함수는 멤버 함수입니다.
            => private 멤버 접근 가능합니다.
            => strategy 패턴은 별도의 클래스로 분리되므로 private 멤버접근 안됨.
    }
};`


# 2일차
// strategy vs policy base design

// => 결국, 클래스가 사용하는 어떤 정책을 "별도의 클래스로 분리해서"
//    교체 할수 있게 하자는 것!!

// strategy			  : interface 를 만들어서 교체 할수 있게
// policy base design : template 인자로 교체


//						  성능						유연성
// strategy				: 가상함수기반. 느리다.		실행시간 교체 가능
// policy base design	: 인라인 치환가능. 빠르다		실행시간 교체 안됨
```
// Edit e;
// e.set_validate(&v1); // v1 정책을 사용하다가
// e.set_validate(&v2); // v2 정책으로 교체, 즉, 다른 정책으로 교체 가능

// std::vector<int, debug_alloc<int>> v1;
// => v1은 debug_alloc 만 사용가능.
```
// => 실행할때 다른 할당기로 교체 안됨.
// => 컨테이너가 실행중에 메모리 할당기를 변경할 이유는 없다!!!
// => 따라서, 이경우는 strategy 보다는 policy base design 이 좋다.

// design pattern
// => 대부분의 객체지향 언어로 구현 가능한 일반적인 디자인 기법
// => 23개 (strategy가 여기에 포함)

// Idioms : 각 언어의 특징을 고려한 디자인 기법
// (C++ Idioms, Java Idioms 등)
// 
// 구글에서 "C++ IDioms" 검색 해 보세요. 1번째 링크
https://en.wikibooks.org/wiki/More_C%2B%2B_Idioms

## 오전 정리
```
// 정리

// 디자인 패턴의 핵심 #1
// => 공통성과 가변성의 분리
// => 변해야 코드는 분리하자는 것!!!


// 1. 변하는 것을 가상함수로 분리 : template method
//	  => 도형편집기 draw()/draw_imp() 예제

// 2. 변하는 것을 별도의 클래스로 분리

// 정책클래스를 어떻게 교체 할것인가 ?
// 인터페이스로 교체 : strategy
//					 Edit/IValidator 예제
// 
// 템플릿 인자로 교체 : policy base design ( C++ Idioms )
//					   std::vector<int, debug_alloc<int>> 예제!!!
//					   STL 이 대부분 이방식으로 설계..!


// 디자인 패턴의 핵심 2.
// => 공통의 기반 클래스를 만들어서 재귀적인 포함을 사용하는 경우가 많습니다.
// => A는 B를 포함하지만 "A 자체도 포함" 가능합니다.
//    A와 B는 공통의 기반 클래스 필요

// 왜 재귀적 포함을 사용하는가? 의도에 따라 다른 패턴!!
// 
// composite : 복합객체를 만들기 위해 재귀적 포함을 사용
// decorator : 객체에 동적으로 기능을 추가하기 위해서 재귀적인 포함을 사용
```


# 여러 계층으로 클래스가 상속 받았을 때 상위 class를 type을 알아오는 방법
C++의 경우는 별도의 정보가 없기 때문에 메뉴얼을 참고해야하고,
C#이나 JAVA의 경우는 관련 정보가 저장되어 있어 확인이 가능.
C#의 경우는 [Object.GetType()](https://learn.microsoft.com/ko-kr/dotnet/api/system.object.gettype?view=net-8.0);