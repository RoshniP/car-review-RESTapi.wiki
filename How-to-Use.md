# 📝 How to Use

URL→ [https://car-review-api.herokuapp.com/](https://car-review-api.herokuapp.com/)

or

If you are running in local env then URL→ [http://localhost:8080/](http://localhost:8080/)

# Authentication

### Register

```jsx
POST /api/auth/auth/register
```

```json
{
"firstName"="admin"
"lastName"="Test"
"password"="admin123"
"email"="admin@admin.com"
}
```

### Login

```jsx
POST /api/auth/auth/login
```

> Body

```html
email:email@gmail.com
password:Test@123
```

### Verify-otp

```jsx
POST /api/auth/auth/verify-otp
```

> Body

```html
email:email@gmail.com
otp:5611
```

### Resend-verify-otp

```jsx
POST /api/auth/auth/resend-verify-otp
```

> Body

```html
email:email@gmail.com
```

# Cars

Bearer <token>

### Get all cars

💡 **Header with token** 

```jsx
GET /api/car/
```

### A car detail

```jsx
GET /api/car/id.  //Id of car
```

### Add a car

```jsx
POST /api/car/
```

> Body

```json
{
"name" = "Mercedes-Benz Maybach GLS"
"modelNo" = "600 4MATIC"
"company" = "Mercedes-Benz"
"category" = "SUV "
"imageUrl" = "https" = "//imgd.aeplcdn.com/664x374/n/cw/ec/95489"
"exterior-right-front-three-quarter.jpeg?q=85"
"power" = "550 bhp"
"engineType" = "3982 cc"
"seating" = "5 seater"
"fuelType" = "Petrol  Automatic (Torque Converter)"
"torque" = "730 Nm"
"price" = "₹ 2.43 Crore"
"rating" = "8 out of 10"
"milage" = "8.5 kmpl"
}
```

### Update a Car

```jsx
PUT /api/car/id
```

> Body

```json
{
"name" = "Mercedes-Benz Maybach GLS"
"modelNo" = "600 4MATIC"
"company" = "Mercedes-Benz"
"category" = "SUV "
"imageUrl" = "https" = "//imgd.aeplcdn.com/664x374/n/cw/ec/95489"
"exterior-right-front-three-quarter.jpeg?q=85"
"power" = "550 bhp"
"engineType" = "3982 cc"
"seating" = "5 seater"
"fuelType" = "Petrol  Automatic (Torque Converter)"
"torque" = "730 Nm"
"price" = "₹ 2.43 Crore"
"rating" = "8 out of 10"
"milage" = "8.5 kmpl"
}
```

### Delete a car

```jsx
DELETE /api/car/id
```

# Review

### Add a review

```jsx
POST /api/car/review/id.   // id of car
```

> Body

```json
{
"title"="Th review"
"description"="test"
"rating"="5"
}
```

### Update a review

```jsx
PUT /api/car/review/id.   // id of review
```

> Body

```json
{
"title"="Th review"
"description"="test"
"rating"="5"
}
```

### Delete  a review

```jsx
DELETE /api/car/review/id.   // id of review
```