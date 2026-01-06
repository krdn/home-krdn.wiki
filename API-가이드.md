# API 가이드

## 개요

home-krdn 프로젝트의 백엔드 API 엔드포인트입니다.

## 시스템 API

### GET /api/system

시스템 메트릭 (CPU, 메모리, 디스크, 업타임)을 반환합니다.

**응답 예시**:
```json
{
  "success": true,
  "data": {
    "cpu": {
      "usage": 16,
      "cores": 16,
      "model": "AMD Ryzen 7 6800H",
      "loadAvg": ["3.59", "2.50", "2.57"]
    },
    "memory": {
      "total": "30.6 GB",
      "used": "19.3 GB",
      "free": "11.3 GB",
      "usage": 63
    },
    "disk": {
      "total": "97.9 GB",
      "used": "27.8 GB",
      "free": "65.1 GB",
      "usage": 28
    },
    "uptime": "2d 9h 26m",
    "hostname": "ubuntu-g713rm"
  }
}
```

---

## Docker API

### GET /api/docker/containers

모든 Docker 컨테이너 목록을 반환합니다.

**응답 예시**:
```json
{
  "success": true,
  "data": {
    "containers": [
      {
        "id": "ee659cd70d69",
        "name": "n8n-worker",
        "image": "docker.n8n.io/n8nio/n8n:latest",
        "state": "running",
        "status": "Up 2 days (healthy)",
        "ports": []
      }
    ],
    "summary": {
      "total": 19,
      "running": 15,
      "stopped": 4
    }
  }
}
```

### POST /api/docker/containers/[id]

컨테이너 제어 (시작/중지/재시작/로그).

**요청 본문**:
```json
{
  "action": "start" | "stop" | "restart" | "logs",
  "tail": 100  // logs 전용
}
```

**응답**:
```json
{
  "success": true,
  "message": "Container started"
}
```

---

## 자동 갱신

프론트엔드에서 사용하는 갱신 주기:
- 시스템 메트릭: **5초**
- 컨테이너 목록: **10초**

## 관련 파일

- `src/lib/docker.ts` - Docker API 클라이언트
- `src/lib/system.ts` - 시스템 메트릭 수집
- `src/hooks/useSystemMetrics.ts` - React 훅
- `src/hooks/useContainers.ts` - React 훅

## 관련 이슈

- #1

