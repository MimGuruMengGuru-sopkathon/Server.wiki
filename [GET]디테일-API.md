|메소드|경로|설명|
|---|---|---|
|GET|/detail?tag=""|태그별 검색|

### Request Header
```
Content-Type: application/json
```

### Response

**성공**
```javascript
{
    "status": 200,
    "success": true,
    "message": "검색 성공!",
    "data": [
        {
            "id": 3,
            "tag": "오늘의밈",
            "imageURI": "https://github.com/MimGuruMengGuru-sopkathon/Server/blob/main/meme-images/2.%20%EC%98%A4%EB%8A%98%EC%9D%98%20%EB%B0%88/image%203.jpg?raw=true"
        },
        {
            "id": 25,
            "tag": "오늘의밈",
            "imageURI": "https://github.com/MimGuruMengGuru-sopkathon/Server/blob/main/meme-images/2.%20%EC%98%A4%EB%8A%98%EC%9D%98%20%EB%B0%88/image%204.jpg?raw=true"
        },
        {
            "id": 23,
            "tag": "오늘의밈",
            "imageURI": "https://raw.githubusercontent.com/MimGuruMengGuru-sopkathon/Server/main/meme-images/2.%20%EC%98%A4%EB%8A%98%EC%9D%98%20%EB%B0%88/image%201.jpg"
        },
        {
            "id": 24,
            "tag": "오늘의밈",
            "imageURI": "https://github.com/MimGuruMengGuru-sopkathon/Server/blob/main/meme-images/2.%20%EC%98%A4%EB%8A%98%EC%9D%98%20%EB%B0%88/image%203.jpg?raw=true"
        },
        {
            "id": 4,
            "tag": "오늘의밈",
            "imageURI": "https://github.com/MimGuruMengGuru-sopkathon/Server/blob/main/meme-images/2.%20%EC%98%A4%EB%8A%98%EC%9D%98%20%EB%B0%88/image%204.jpg?raw=true"
        },
        {
            "id": 22,
            "tag": "오늘의밈",
            "imageURI": "https://github.com/MimGuruMengGuru-sopkathon/Server/blob/main/meme-images/2.%20%EC%98%A4%EB%8A%98%EC%9D%98%20%EB%B0%88/image%201.jpg?raw=true"
        }
    ]
}
```