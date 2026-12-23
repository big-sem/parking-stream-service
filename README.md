# Parking Stream Service (MediaMTX + Caddy)


## Архитектур


- **MediaMTX**: Камераас `1935` портоор RTMP stream хүлээн авч HLS болгон хувиргана. Мөн `fmp4` форматаар `./recordings` хавтсанд 7 хоног (`168h`) бичлэг хадгалж, хуучныг нь автоматаар устгана (`Playback` сервер `9996` порт дээр ажиллана).
- **Caddy**: Let's Encrypt-ээр автоматаар SSL сертификат авч `https://<STREAM_DOMAIN>` дээр HLS (`/*`), MediaMTX API (`/mediamtx-api/*`), болон Playback (`/playback/*`) замуудыг прокси хийнэ.

---


```bash
sudo ufw allow 80/tcp
sudo ufw allow 443/tcp
sudo ufw allow 1935/tcp
```

---

## 2. Deploy хийх

```bash
git clone https://github.com/big-sem/parking-stream-service.git
cd parking-stream-service

cp .env.example .env

docker compose up -d
```

```bash
docker compose logs -f
```

---

## 3. Шалгах

Сервис ассаны дараа API ажиллаж байгааг шалгана:
```bash
curl https://stream.open-spot.ai/mediamtx-api/v3/paths/list
```

---

## 4. Камер дээрх RTMP тохиргоо

Камерын вэб тохиргооны **RTMP** хэсэгт:
- **Enable**: `✓`
- **Protocol Type**: `Standard`
- **Stream Type**: `Main Stream` (эсвэл `Sub Stream`)
- **Server**: `stream.iqparkingg.clix.mn` *(зөвхөн домэйн эсвэл IP)*
- **Port**: `1935`
- **App Name**: `<PARKING_ID>`
- **Stream ID**: `cam1` *(2 дахь камер бол `cam2`)*
- **Video Encoding**: **H.264** байх шаардлагатай.

---


## 5. Deploy stack

```bash
docker context create sem-ops-2 --docker "host=ssh://root@174.138.31.158"
```

```bash
docker context use sem-ops-2
export DOCKER_API_VERSION=1.43
docker stack deploy --with-registry-auth -c docker-compose.prod.yml stream-open-spot-prod
```