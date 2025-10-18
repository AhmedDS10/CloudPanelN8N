إعداد **n8n** و **PostgreSQL** داخل Docker، وربطهما مع **CloudPanel** بحيث CloudPanel يعمل كـ **Reverse Proxy** لتطبيق n8n.

سنفترض أن CloudPanel وDocker موجودان على **نفس الخادم**، وهدفنا النهائي أن تفتح:

```
https://n8n.example.com
```

ويظهر أمامك واجهة n8n (التي تعمل فعليًا داخل Docker).

---

## 🧩 أولاً: ملف `docker-compose.yml`

أنشئ مجلد في `/opt/n8n` مثلاً، وضع فيه هذا الملف:

```yaml
version: "3.8"

services:
  postgres:
    image: postgres:16
    container_name: postgres_n8n
    restart: always
    environment:
      POSTGRES_USER: n8n
      POSTGRES_PASSWORD: strongpassword
      POSTGRES_DB: n8n
    volumes:
      - ./data/postgres:/var/lib/postgresql/data

  n8n:
    image: n8nio/n8n:latest
    container_name: n8n
    restart: always
    ports:
      - "5678:5678"
    environment:
      DB_TYPE: postgresdb
      DB_POSTGRESDB_HOST: postgres
      DB_POSTGRESDB_PORT: 5432
      DB_POSTGRESDB_USER: n8n
      DB_POSTGRESDB_PASSWORD: strongpassword
      DB_POSTGRESDB_DATABASE: n8n
      N8N_HOST: n8n.example.com
      N8N_PORT: 5678
      N8N_PROTOCOL: http
      WEBHOOK_URL: https://n8n.example.com/
      GENERIC_TIMEZONE: Europe/Berlin
    depends_on:
      - postgres
    volumes:
      - ./data/n8n:/home/node/.n8n
    networks:
      - n8n_net

networks:
  n8n_net:
    driver: bridge
```

---

## ⚙️ ثانياً: تشغيل الحاويات

```bash
docker compose up -d
```

الآن:

* PostgreSQL يعمل في الخلفية.
* n8n يعمل على `http://localhost:5678`

---

## 🌐 ثالثاً: إعداد CloudPanel كـ Reverse Proxy

1. ادخل إلى CloudPanel:
   `https://your-server-ip:8443`

2. أنشئ موقعًا جديدًا:

   * Domain: `n8n.example.com`
   * Site Type: **Reverse Proxy**
   * PHP Version: لا يهم (سيُلغى لاحقًا)
   * Save.

3. بعد الإنشاء، افتح إعدادات الموقع:

   * من القائمة الجانبية: **Settings → Application Type**
   * اختر **Reverse Proxy**
   * في حقل **Destination URL** أدخل:

     ```
     http://127.0.0.1:5678
     ```

4. من تبويب **SSL Certificates**:

   * فعّل **Let's Encrypt SSL** (للحصول على HTTPS مجانًا).

---

## ✅ النتيجة

الآن عندما تفتح المتصفح على:

```
https://n8n.example.com
```

سيستقبل CloudPanel الطلب، ويوجهه داخليًا إلى:

```
http://127.0.0.1:5678
```

أي إلى تطبيق n8n داخل Docker.

---

## 💡 ملاحظات مفيدة

* إذا كان CloudPanel وDocker على **خوادم منفصلة**، استخدم عنوان IP الخارجي بدل `127.0.0.1`.

* لتغيير منفذ n8n، غيّر في `docker-compose.yml` السطر:

  ```yaml
  - "5678:5678"
  ```

  واستخدم المنفذ الجديد في CloudPanel.

* لتحديث n8n لاحقًا:

  ```bash
  docker compose pull
  docker compose up -d
  ```

---
