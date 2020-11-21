|메소드|경로|설명|
|---|---|---|
|GET|/main/keyword?tag=""|키워드 검색|

### Request Header
```
Content-Type: application/json
```

### Response

> ex) baseURI:3000/main/keyword?tag=퇴사짤

**성공**
```javascript
{
    "status": 200,
    "success": true,
    "message": "데이터 가져오기 성공",
    "data": [
        {
            "id": 5,
            "tag": "퇴사짤",
            "imageURI": "https://github.com/MimGuruMengGuru-sopkathon/Server/blob/main/meme-images/2.%20%ED%82%A4%EC%9B%8C%EB%93%9C%EB%B3%84%20%EC%B6%94%EC%B2%9C%20%EB%B0%88/image%201.png?raw=true"
        },
        {
            "id": 6,
            "tag": "퇴사짤",
            "imageURI": "https://github.com/MimGuruMengGuru-sopkathon/Server/blob/main/meme-images/2.%20%ED%82%A4%EC%9B%8C%EB%93%9C%EB%B3%84%20%EC%B6%94%EC%B2%9C%20%EB%B0%88/image%202.png?raw=true"
        },
        {
            "id": 7,
            "tag": "퇴사짤",
            "imageURI": "https://github.com/MimGuruMengGuru-sopkathon/Server/blob/main/meme-images/2.%20%ED%82%A4%EC%9B%8C%EB%93%9C%EB%B3%84%20%EC%B6%94%EC%B2%9C%20%EB%B0%88/image%203.png?raw=true"
        },
        {
            "id": 8,
            "tag": "퇴사짤",
            "imageURI": "https://github.com/MimGuruMengGuru-sopkathon/Server/blob/main/meme-images/2.%20%ED%82%A4%EC%9B%8C%EB%93%9C%EB%B3%84%20%EC%B6%94%EC%B2%9C%20%EB%B0%88/image%204.png?raw=true"
        },
        {
            "id": 9,
            "tag": "퇴사짤",
            "imageURI": "https://github.com/MimGuruMengGuru-sopkathon/Server/blob/main/meme-images/2.%20%ED%82%A4%EC%9B%8C%EB%93%9C%EB%B3%84%20%EC%B6%94%EC%B2%9C%20%EB%B0%88/image%205.png?raw=true"
        },
        {
            "id": 10,
            "tag": "퇴사짤",
            "imageURI": "https://github.com/MimGuruMengGuru-sopkathon/Server/blob/main/meme-images/2.%20%ED%82%A4%EC%9B%8C%EB%93%9C%EB%B3%84%20%EC%B6%94%EC%B2%9C%20%EB%B0%88/image%206.png?raw=true"
        },
        {
            "id": 11,
            "tag": "퇴사짤",
            "imageURI": "https://github.com/MimGuruMengGuru-sopkathon/Server/blob/main/meme-images/2.%20%ED%82%A4%EC%9B%8C%EB%93%9C%EB%B3%84%20%EC%B6%94%EC%B2%9C%20%EB%B0%88/image%207.png?raw=true"
        }
    ]
}
```