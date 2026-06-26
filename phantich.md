## Phân tích yêu cầu

### API 1: Kiểm tra hệ thống

* **Method:** `GET`
* **Endpoint:** `/health`

Kết quả:

```json
{
    "message": "API is running"
}
```

---

### API 2: Lấy danh sách khóa học

* **Method:** `GET`
* **Endpoint:** `/courses`

Kết quả:

* Trả về toàn bộ danh sách khóa học.

---

### API 3: Xem chi tiết khóa học

* **Method:** `GET`
* **Endpoint:** `/courses/{course_id}`

Yêu cầu:

* Nếu `course_id <= 0` → trả về lỗi `400 Bad Request`.
* Nếu không tìm thấy khóa học → trả về lỗi `404 Not Found`.
* Nếu tìm thấy → trả về thông tin khóa học.

---

# Code `main.py`

```python
from fastapi import FastAPI, HTTPException

app = FastAPI()

courses = [
    {
        "id": 1,
        "code": "PY101",
        "name": "Python Basic",
        "level": "beginner",
        "price": 1500000
    },
    {
        "id": 2,
        "code": "FA101",
        "name": "FastAPI Basic",
        "level": "beginner",
        "price": 2000000
    },
    {
        "id": 3,
        "code": "DB101",
        "name": "Database Basic",
        "level": "beginner",
        "price": 1800000
    }
]


# API 1: Kiểm tra hệ thống
@app.get("/health")
def health():
    return {
        "message": "API is running"
    }


# API 2: Lấy danh sách khóa học
@app.get("/courses")
def get_courses():
    return {
        "message": "Danh sách khóa học",
        "data": courses
    }


# API 3: Xem chi tiết khóa học
@app.get("/courses/{course_id}")
def get_course(course_id: int):
    if course_id <= 0:
        raise HTTPException(
            status_code=400,
            detail="course_id phải lớn hơn 0"
        )

    for course in courses:
        if course["id"] == course_id:
            return {
                "message": "Thông tin khóa học",
                "data": course
            }

    raise HTTPException(
        status_code=404,
        detail="Không tìm thấy khóa học"
    )
```

---

# Kết quả mong đợi

### 1. `GET /health`

```json
{
    "message": "API is running"
}
```

---

### 2. `GET /courses`

```json
{
    "message": "Danh sách khóa học",
    "data": [
        {
            "id": 1,
            "code": "PY101",
            "name": "Python Basic",
            "level": "beginner",
            "price": 1500000
        },
        {
            "id": 2,
            "code": "FA101",
            "name": "FastAPI Basic",
            "level": "beginner",
            "price": 2000000
        },
        {
            "id": 3,
            "code": "DB101",
            "name": "Database Basic",
            "level": "beginner",
            "price": 1800000
        }
    ]
}
```

---

### 3. `GET /courses/2`

```json
{
    "message": "Thông tin khóa học",
    "data": {
        "id": 2,
        "code": "FA101",
        "name": "FastAPI Basic",
        "level": "beginner",
        "price": 2000000
    }
}
```

---

### 4. `GET /courses/100`

```json
{
    "detail": "Không tìm thấy khóa học"
}
```

**HTTP Status:** `404 Not Found`

---

### 5. `GET /courses/0`

```json
{
    "detail": "course_id phải lớn hơn 0"
}
```

**HTTP Status:** `400 Bad Request`

---