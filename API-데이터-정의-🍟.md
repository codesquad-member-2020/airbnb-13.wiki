# 에어비앤비 프로젝트 api

# API 데이터 정의

## 로그인

http://3.34.159.241/api/github-login



## 로그아웃

http://3.34.159.241/api/logout



## 요금 + 숙소 데이터

`GET` http://3.34.159.241/api/rooms?page=1

- Param추가
  - adults
  - children
  - infants
  - checkin
  - checkout
  - minimum-price
  - maximum-price

예시) http://3.34.159.241/api/rooms?page=1&adults=1&children=1&infants=1&checkin=2020-01-01&checkout=2020-01-05&minimum-price=10&maximum-price=100

```json
{
    "price": {
        "price": [
            2,
            1,
            3,
            8,
            3,
            17,
            15,
            21,
            37,
            37,
            52,
            40,
            70,
            71,
            120,
            22,
            16,
            0,
            0,
            0
        ],
        "averagePrice": 76,
        "minPrice": 18,
        "maxPrice": 100,
        "priceGap": 5
    },
    "room": [
        {
            "id": 1,
            "superHost": false,
            "location": "Seattle",
            "title": "Stylish Queen Anne Apartment",
            "price": 85,
            "reviewScore": 10.0,
            "thumbnail": "https://a1.muscache.com/ac/pictures/67560560/cfe47d69_original.jpg?interpolation=lanczos-none&size=large_cover&output-format=jpg&output-quality=70",
            "discountPrice": null,
            "totalPrice": 340
        },
        {
            "id": 4,
            "superHost": false,
            "location": "Seattle",
            "title": "Queen Anne Chateau",
            "price": 100,
            "reviewScore": 0.0,
            "thumbnail": "https://a0.muscache.com/ac/pictures/94146944/6302c803_original.jpg?interpolation=lanczos-none&size=large_cover&output-format=jpg&output-quality=70",
            "discountPrice": null,
            "totalPrice": 400
        }],

}
```

## 예약 화면 미리보기 (미구현)

숙소를 클릭시 

쿠키가 있을 때만 적용

Param 반드시 추가

- adults
- children
- infants
- checkin
- checkout

`GET` http://3.34.159.241/api/rooms/{id}?adults=1&children=1&infants=1&checkin=2020-01-01&checkout=2020-01-05

id는 숙소의 id

```json
{
    "price": 85,
    "checkIn": "2020-01-01",
    "checkOut": "2020-01-05",
    "guestCount": 3,
    "cleaningFee": 0,
    "serviceFee": 4,
    "occupancyFee": 4,
    "totalPrice": 348
}
```





## 예약하기

예약 버튼 누를 시 (클라이언트에서 서버로) 

쿠키가 있을 때만 적용

`POST` http://3.34.159.241/api/rooms/{id}

```json
{
	"adults": 2, 
	"children": 1, 
	"infants": 1, 
	"checkIn": "2020-10-10", 
	"checkOut": "2020-10-11",
}
```

응답

```
OK
```



## 마이페이지

쿠키가 있을 때만 적용

유저가 여러개의 예약이 가능

`GET` http://3.34.159.241/api/my-page

``` json
[
    {
        "title": "Stylish Queen Anne Apartment",
        "location": "Seattle",
        "thumbnail": "https://a1.muscache.com/ac/pictures/67560560/cfe47d69_original.jpg?interpolation=lanczos-none&size=large_cover&output-format=jpg&output-quality=70",
        "checkIn": "2020-01-01",
        "checkOut": "2020-01-02",
        "guestCount": {
            "adult": 1,
            "child": 1,
            "infant": 3
        },
        "totalPrice": 85
    },
    {
        "title": "New Modern House-Amazing water view",
        "location": "Seattle",
        "thumbnail": "https://a2.muscache.com/ac/pictures/b4324e0f-a41b-4614-85a5-0e58c1983b99.jpg?interpolation=lanczos-none&size=large_cover&output-format=jpg&output-quality=70",
        "checkIn": "2020-02-01",
        "checkOut": "2020-02-05",
        "guestCount": {
            "adult": 1,
            "child": 1,
            "infant": 0
        },
        "totalPrice": 3900
    }
]
```