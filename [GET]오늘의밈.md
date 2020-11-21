## 오늘의 밈 (김정재)

|메소드|경로|짧은 설명|
|---|---|---|
|GET|/main/today|오늘의밈|

### Request Header

```
Content-Type: application/json
```

### Response

### 성공

```
{
    "status": 200,
    "success": true,
    "message": "데이터 가져오기 성공",
    "data": [
        {
            "id": 1,
            "tag": "오늘의밈",
            "imageURI": "https://github.com/MimGuruMengGuru-sopkathon/Server/blob/main/meme-images/2.%20%EC%98%A4%EB%8A%98%EC%9D%98%20%EB%B0%88/image%201.jpg?raw=true"
        },
        {
            "id": 2,
            "tag": "오늘의밈",
            "imageURI": "https://raw.githubusercontent.com/MimGuruMengGuru-sopkathon/Server/main/meme-images/2.%20%EC%98%A4%EB%8A%98%EC%9D%98%20%EB%B0%88/image%201.jpg"
        },
        {
            "id": 3,
            "tag": "오늘의밈",
            "imageURI": "https://github.com/MimGuruMengGuru-sopkathon/Server/blob/main/meme-images/2.%20%EC%98%A4%EB%8A%98%EC%9D%98%20%EB%B0%88/image%203.jpg?raw=true"
        },
        {
            "id": 4,
            "tag": "오늘의밈",
            "imageURI": "https://github.com/MimGuruMengGuru-sopkathon/Server/blob/main/meme-images/2.%20%EC%98%A4%EB%8A%98%EC%9D%98%20%EB%B0%88/image%204.jpg?raw=true"
        },
        {
            "id": 5,
            "tag": "키워드별",
            "imageURI": "https://github.com/MimGuruMengGuru-sopkathon/Server/blob/main/meme-images/2.%20%ED%82%A4%EC%9B%8C%EB%93%9C%EB%B3%84%20%EC%B6%94%EC%B2%9C%20%EB%B0%88/image%201.png?raw=true"
        },
        {
            "id": 6,
            "tag": "키워드별",
            "imageURI": "https://github.com/MimGuruMengGuru-sopkathon/Server/blob/main/meme-images/2.%20%ED%82%A4%EC%9B%8C%EB%93%9C%EB%B3%84%20%EC%B6%94%EC%B2%9C%20%EB%B0%88/image%202.png?raw=true"
        },
        {
            "id": 7,
            "tag": "키워드별",
            "imageURI": "https://github.com/MimGuruMengGuru-sopkathon/Server/blob/main/meme-images/2.%20%ED%82%A4%EC%9B%8C%EB%93%9C%EB%B3%84%20%EC%B6%94%EC%B2%9C%20%EB%B0%88/image%203.png?raw=true"
        },
        {
            "id": 8,
            "tag": "키워드별",
            "imageURI": "https://github.com/MimGuruMengGuru-sopkathon/Server/blob/main/meme-images/2.%20%ED%82%A4%EC%9B%8C%EB%93%9C%EB%B3%84%20%EC%B6%94%EC%B2%9C%20%EB%B0%88/image%204.png?raw=true"
        }
    ]
}
```

### 실패
