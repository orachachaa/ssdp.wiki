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

`Class Shape`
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
