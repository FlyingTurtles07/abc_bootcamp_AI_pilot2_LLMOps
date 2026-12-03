# abc_bootcamp_AI_pilot2_LLMOps

4일차
LLMOps 기초 3일차 학습 정리 – Python 함수부터 클래스와 상속까지

LLMOps 기초 교육 3일차에는 Python의 주요 문법을 공부했다.

처음에는 함수와 클래스가 단순히 코드를 작성하는 방법이라고 생각했는데, 실습을 진행하면서 데이터를 관리하고 기능을 나누어 프로그램을 구성하는 데 중요한 역할을 한다는 것을 알게 되었다.

이번 수업에서는 장바구니(Cart)를 예제로 활용해 변수와 객체의 관계부터 함수, 예외 처리, 클래스, 상속까지 차근차근 실습했다.

오늘 배운 내용을 복습하는 의미로 기억에 남는 개념들을 정리해 보았다.

1. 변수와 객체의 관계 – 이름표와 실제 데이터

Python에서 변수를 단순히 값을 담는 상자로 생각했는데, 실제로는 객체를 가리키는 이름표에 가깝다는 것을 배웠다.

python
cart = ["사과", "우유"]
my_cart = cart

my_cart.append("빵")

print(cart)


실행 결과는 다음과 같다.

python
['사과', '우유', '빵']


my_cart에만 빵을 추가했는데 cart에도 빵이 추가되었다.

이유는 두 변수가 같은 리스트 객체를 가리키고 있기 때문이다.

여기서 ==와 is의 차이도 배웠다.

== : 내용이나 값이 같은지 비교
is : 실제로 같은 객체인지 비교

또한 복사에도 차이가 있었다.

b = a : 같은 객체를 공유
a.copy() : 바깥 리스트만 복사하는 얕은 복사
copy.deepcopy(a) : 내부 데이터까지 복사하는 깊은 복사

특히 리스트 안에 딕셔너리처럼 또 다른 객체가 들어 있는 경우에는 얕은 복사만으로 완전히 분리되지 않는다는 점이 기억에 남았다.

AI 대화 기록이나 프롬프트 데이터를 여러 곳에서 사용할 때도 이런 객체 공유 문제를 주의해야겠다고 생각했다.

2. 컴프리헨션 – 반복문을 간단하게 작성하기

컴프리헨션은 반복문을 한 줄로 간결하게 표현하는 문법이다.

처음에는 조금 낯설었지만 일반적인 for문과 비교해 보니 이해하기 쉬웠다.

python
cart = [
    {"name": "사과", "price": 1500, "qty": 3},
    {"name": "우유", "price": 2800, "qty": 1}
]

names = [item["name"] for item in cart]

print(names)


실행 결과

python
['사과', '우유']


상품 이름만 모으는 작업을 한 줄로 작성할 수 있었다.

조건을 추가하는 것도 가능하다.

python
expensive = [
    item["name"]
    for item in cart
    if item["price"] >= 2000
]


또한 딕셔너리 컴프리헨션으로 상품 이름과 수량을 연결할 수도 있다.

python
quantities = {
    item["name"]: item["qty"]
    for item in cart
}


반복문을 간결하게 작성할 수 있다는 점이 좋았고, 앞으로 데이터 전처리나 메시지 정리에도 활용할 수 있을 것 같다.

3. 함수 – 반복되는 기능을 하나로 만들기

함수는 특정 기능을 수행하도록 코드를 묶어 놓은 것이다.

python
def price_with_vat(price, rate=0.1):
    return int(price * (1 + rate))

print(price_with_vat(10000))


실행 결과는 11000이다.

여기서 rate=0.1은 기본값으로, 별도로 입력하지 않으면 10%를 적용한다.

이번에 특히 기억해야 할 부분은 print()와 return의 차이다.

python
def show(x):
    print(x * 2)

def calc(x):
    return x * 2

a = show(5)
b = calc(5)

print(a, b)


실행 결과

text
10
None 10


show()는 화면에 출력만 하고 값을 돌려주지 않는다. 반면 calc()는 계산 결과를 반환한다.

처음에는 둘이 비슷하다고 생각했는데, 다른 코드에서 결과를 다시 사용하려면 return이 필요하다는 것을 이해했다.

함수의 인자를 전달하는 방법도 배웠다.

위치 인자: order("사과", 3)
키워드 인자: order("사과", qty=3)
*args: 여러 위치 인자를 튜플로 받음
**kwargs: 여러 키워드 인자를 딕셔너리로 받음

이러한 기능을 이용하면 상황에 따라 유연하게 함수를 만들 수 있다.

4. 스코프와 예외 처리 – 오류를 이해하고 관리하기

스코프는 변수를 사용할 수 있는 범위다.

함수 안에서 만든 변수는 기본적으로 함수 안에서만 사용할 수 있다.

python
rate = 0.1

def vat(price):
    total = price * (1 + rate)
    return total

print(vat(1000))


함수 바깥의 rate는 함수 안에서도 사용할 수 있지만, 함수 안에서 만든 total은 함수 밖에서 바로 사용할 수 없다.

다음으로 예외 처리도 실습했다.

사용자가 숫자를 입력해야 하는 상황에서 문자를 입력하면 오류가 발생한다.

이럴 때 try와 except를 사용한다.

python
try:
    qty = int(input("수량: "))

except ValueError:
    print("숫자로 입력해 주세요")
    qty = 1

print(qty)


주요 예외도 정리해 보았다.

ValueError: 잘못된 값
ZeroDivisionError: 0으로 나누기
KeyError: 없는 딕셔너리 키
IndexError: 리스트 범위 초과
TypeError: 자료형이 맞지 않는 연산

그리고 else, finally, raise도 배웠다.

특히 raise는 개발자가 직접 오류를 발생시키는 방법이다.

python
def add_item(cart, name, price, qty=1):
    if price < 0 or qty <= 0:
        raise ValueError("잘못된 가격 또는 수량")


사용자가 잘못된 값을 입력했을 때 그냥 넘어가지 않고 오류를 알려주는 방식이다.

LLM 서비스를 운영할 때도 API 요청 실패나 잘못된 데이터 입력 등이 발생할 수 있으므로 꼭 필요한 개념이라고 생각했다.

5. 일급 객체와 클로저 – 함수도 값처럼 사용할 수 있다

Python에서는 함수도 일반적인 값처럼 변수에 저장하거나 다른 함수에 전달할 수 있다.

python
def greet(name):
    return f"{name}님 안녕하세요"

hello = greet

print(hello("민수"))


함수 이름 뒤에 괄호가 없으면 함수 자체를 의미하고, 괄호를 붙이면 실행한다는 점도 배웠다.

또한 lambda를 사용하면 간단한 함수를 한 줄로 작성할 수 있다.

python
cart = [
    {"name": "우유", "price": 2800},
    {"name": "사과", "price": 1500}
]

result = sorted(
    cart,
    key=lambda item: item["price"]
)


상품을 가격순으로 정렬하는 예제다.

클로저는 함수가 바깥쪽 함수의 변수를 기억하는 개념이다.

python
def make_discount(rate):

    def apply(price):
        return int(price * (1 - rate))

    return apply

ten = make_discount(0.1)

print(ten(5000))


실행 결과는 4500이다.

함수 실행이 끝났는데도 안쪽 함수가 rate 값을 기억한다는 점이 신기했다.

6. 클래스와 객체 – 데이터와 기능을 하나로 묶기

이번 수업에서 가장 중요하게 느낀 부분이다.

처음에는 장바구니의 데이터와 기능을 각각 따로 만들었다.

그런데 이렇게 작성하면 관련된 코드가 여러 곳에 흩어져 관리하기 어려워진다.

그래서 클래스라는 개념을 사용한다.

클래스는 객체를 만들기 위한 설계도이고, 객체는 그 설계도를 바탕으로 실제 만든 것이다.

python
class Cart:

    def __init__(self, owner):
        self.owner = owner
        self.items = []

    def add(self, name):
        self.items.append(name)

    def count(self):
        return len(self.items)


minsu = Cart("민수")
minsu.add("사과")

print(minsu.count())


여기서 기억해야 할 내용은 다음과 같다.

class : 클래스를 만드는 키워드
__init__ : 객체를 생성할 때 자동으로 실행되는 초기화 메서드
self : 현재 객체 자신
self.owner : 객체마다 별도로 가지는 데이터
def : 클래스 안에서 기능을 정의할 때 사용

민수의 장바구니와 지영의 장바구니를 각각 만들면 서로 다른 데이터를 관리할 수 있다.

클래스 변수와 인스턴스 변수

클래스 변수는 모든 객체가 공통으로 사용하는 값이고, 인스턴스 변수는 객체마다 따로 가지는 값이다.

python
class Cart:
    FREE_SHIPPING = 30000

    def __init__(self, owner):
        self.owner = owner
        self.items = []


여기서 FREE_SHIPPING은 클래스 변수이고 owner와 items는 인스턴스 변수다.

특히 리스트처럼 변경 가능한 데이터는 객체마다 독립적으로 사용해야 하므로 __init__ 안에서 만드는 것이 중요하다.

7. Cart 클래스 실습 – 장바구니 기능을 하나로 묶기

앞에서 배운 내용을 활용해 장바구니 클래스를 만들어 보았다.

python
class Cart:
    FREE_SHIPPING = 30000

    def __init__(self, owner):
        self.owner = owner
        self.items = []

    def add(self, name, price, qty=1):
        if price < 0 or qty <= 0:
            raise ValueError("잘못된 값")

        for item in self.items:
            if item["name"] == name:
                item["qty"] += qty
                return

        self.items.append({
            "name": name,
            "price": price,
            "qty": qty
        })

    def total(self):
        subtotal = sum(
            item["price"] * item["qty"]
            for item in self.items
        )

        return subtotal + (
            0 if subtotal >= self.FREE_SHIPPING else 3000
        )

    def receipt(self):
        lines = [
            f"{item['name']} x{item['qty']}"
            for item in self.items
        ]

        return (
            f"[{self.owner}] "
            f"{', '.join(lines)} → "
            f"{self.total():,}원"
        )


minsu = Cart("민수")
minsu.add("사과", 1500, 3)
minsu.add("우유", 2800)

print(minsu.receipt())


이전에는 함수에 장바구니를 계속 전달해야 했지만, 이제는 minsu.add(), minsu.total(), minsu.receipt()처럼 객체에게 기능을 요청하는 방식으로 바뀌었다.

데이터와 기능을 하나로 관리한다는 것이 어떤 의미인지 조금 더 이해할 수 있었다.

상품도 객체로 만들기

한 단계 더 나아가 상품(Product) 자체도 클래스로 만들 수 있다.

python
class Product:
    def __init__(self, name, price):
        self.name = name
        self.price = price


class Cart:
    def __init__(self, owner):
        self.owner = owner
        self.lines = []

    def add(self, product, qty=1):
        self.lines.append((product, qty))

    def total(self):
        return sum(
            product.price * qty
            for product, qty in self.lines
        )


apple = Product("사과", 1500)

minsu = Cart("민수")
minsu.add(apple, 3)

print(minsu.total())


실행 결과는 4500이다.

여기서 Product는 상품 정보를 관리하고 Cart는 상품 객체와 수량을 관리한다.

즉, 상품과 장바구니가 서로 다른 역할을 담당한다.

이렇게 객체를 나누면 프로그램을 더 체계적으로 구성할 수 있다는 점을 배웠다.

8. 상속 – 기존 클래스의 기능을 물려받기

마지막으로 상속을 배웠다.

상속은 기존 클래스의 기능을 새로운 클래스에서 물려받아 사용하는 방법이다.

python
class Animal:
    def speak(self):
        return "..."

    def hello(self):
        return "안녕 " + self.speak()


class Dog(Animal):
    def speak(self):
        return "멍"


print(Animal().hello())
print(Dog().hello())


실행 결과

text
안녕 ...
안녕 멍


Dog는 Animal의 기능을 물려받았지만 speak()는 새롭게 정의했다.

이것을 메서드 오버라이딩이라고 한다.

또한 super()를 이용하면 부모 클래스의 초기화 기능을 그대로 사용할 수 있다.

기존 코드를 모두 다시 작성하지 않아도 된다는 점에서 상속의 장점을 이해할 수 있었다.

9. 3일차 학습을 마치며

이번 수업에서 배운 내용을 간단히 정리하면 다음과 같다.

학습 내용	기억할 핵심
변수와 객체	변수는 객체를 가리키는 이름표
얕은 복사와 깊은 복사	객체를 어디까지 복사하는지의 차이
컴프리헨션	반복문을 간결하게 작성
함수	기능을 나누고 재사용
스코프	변수의 사용 범위
예외 처리	오류 상황에 대응
일급 객체	함수도 값처럼 사용
클로저	함수가 바깥 변수를 기억
클래스	데이터와 기능을 하나로 관리
상속	기존 기능을 물려받아 재사용

개인적으로 가장 기억에 남는 부분은 장바구니 예제였다.

처음에는 변수와 함수가 각각 따로 있었지만, 함수를 이용해 기능을 나누고 마지막에는 클래스로 묶으면서 코드의 구조가 달라지는 것을 직접 확인할 수 있었다.

아직은 코드를 보면서 따라가는 단계이지만, 각각의 문법이 왜 필요한지 조금씩 이해하게 된 것 같다.

LLMOps도 결국 Python을 기반으로 데이터를 관리하고 여러 기능을 연결해 AI 서비스를 만드는 과정이라고 생각한다.

앞으로 API 호출, 프롬프트 관리, 대화 기록 관리 등을 공부할 때 오늘 배운 함수와 클래스 개념이 많은 도움이 될 것 같다.

오늘의 한 줄 정리

코드를 작성하는 것만큼 중요한 것은 데이터를 잘 관리하고, 기능을 나누고, 서로 연결하여 이해하기 쉬운 프로그램을 만드는 것이다.

#LLMOps #Python기초 #AI교육 #파이썬공부 #Python함수 #Python클래스 #객체지향프로그래밍 #예외처리 #컴프리헨션 #클로저 #상속 #생성형AI
