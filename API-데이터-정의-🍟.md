# 에어비앤비 프로젝트 api

# API 데이터 정의

## 숙소 데이터

`GET` http://13.124.68.34/api/rooms?page=1

- Param추가
  - adults
  - children
  - infants
  - checkin
  - checkout
  - minimum-price
  - maximum-price

예시) http://13.124.68.34/api/rooms?page=1&adults=1&children=1&infants=1&checkin=2020-01-01&checkout=2020-01-05&minimum-price=10&maximum-price=100


```json
{
	"superHost" : true, 
	"location": "seoul",
	"title": "High-End Studio! ~ In the heart of Seoul", 
	"price": 50000, 
	"reviewScore": 9.8, 
	"thumbnail": "https://a0.muscache.com/im/pictures/64453da3-bd55-4957-9f7f-faad648b4185.jpg?aki_policy=xx_large", 
	"totalPrice": 50000,
        "discountedPrice": 45000
}
```

## 요금

```json
{
	"averagePrice": 1400000000, 
	"price": [
        1,
        2,
        3,
        4,
        5,
        6,
        7,
        8,
        9,
        10,
        11,
        12,
        13,
        14,
        15,
        16,
        17,
        18,
        19,
        20
	],
    "minPrice": 100,
    "maxPrice": 1000,
    "priceGap": 100
}
```

## 예약 화면
숙소를 클릭시 

`GET` http://13.124.68.34/api/rooms/{id}

id는 숙소의 id

```json
{
	"price": 75000, 
	"checkIn": "2020-10-10", 
	"checkOut": "2020-10-11",
	"guestCount": 4, 
	"cleaningFee": 5000, 
	"serviceFee": 5000, 
	"occupancyFee": 5000, 
	"totalPrice": 90000
}
```

## 예약하기
예약 버튼 누를 시 (클라이언트에서 서버로)

`POST` http://13.124.68.34/api/rooms/{id}

```json
{
	"adult": 2, 
	"child": 1, 
	"infant": 1, 
	"checkIn": "2020-10-10", 
	"checkOut": "2020-10-11",
}
```

응답
```
OK
```


## 마이페이지
`GET` http://13.124.68.34/api/my-page
```json
{
	"title": "코드스쿼드",
	"location": "836-24 Yeoksam-dong, Gangnam-gu, Seoul", 
	"thumbnail": "https://a0.muscache.com/im/pictures/64453da3-bd55-4957-9f7f-faad648b4185.jpg?aki_policy=xx_large", 
	"checkIn": "2020-10-10", 
	"checkOut": "2020-10-11", 
	"guestCount": {
		"adult": 2, 
		"child": 1, 
		"infant": 1
	}, 
	"totalPrice": 90000
}
```