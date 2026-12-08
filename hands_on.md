# Hands-on: распознавание объектов на фото с Amazon Rekognition

## Цель

Научиться вызывать Amazon Rekognition (`DetectLabels`) для фото из S3 под IAM-ролью, без ключей доступа, и увидеть, как сервис реагирует на неверный формат, превышение лимита размера и нехватку прав.

Сценарий: в TimeCapsule пользователь загружает фото в капсулу, а сервис автоматически определяет, что на нём изображено (метки для поиска и подписей).

Основа: руководство AWS «Detecting labels in an image» (Amazon Rekognition Developer Guide). Сценарий свой: фото из бакета проекта, роль с минимальными правами, три проверки «что будет, если».

## Что нужно перед началом

- Аккаунт AWS с правом создавать IAM-роли и S3-бакеты
- Регион **eu-central-1** (Frankfurt)
- 4 тестовых файла:
  - `images.jpg`: обычное фото в JPG
  - `kanenori-landscape-10551747.jpg`: JPG больше 5 МБ (в моём случае 5.1 МБ)
  - `mxj_files-seagull-27431_512.gif`: файл в неподдерживаемом формате (GIF)
  - ещё одно обычное фото (по желанию)
- Доступ к AWS CloudShell

Все ресурсы называем с префиксом `ind-` и тегом `Lab` = `individual`.

## Шаги

### 1. Бакет с фото

1. **S3 → Create bucket**
2. **Bucket name:** `ind-timecapsule-rekog-<уникальный суффикс>`, регион eu-central-1
3. **Block all public access:** оставить включённым
4. **Tags:** `Lab` = `individual` → **Create bucket**
5. **Upload:** загрузи тестовые файлы

### 2. IAM-роль

1. **IAM → Roles → Create role**
2. **Trusted entity type:** AWS account → This account → Next (политики не выбираем)
3. **Role name:** `ind-rekog-role`, тег `Lab` = `individual` → **Create role**
4. Открой роль → **Add permissions → Create inline policy → JSON**, имя `ind-rekog-policy`:

```json
{
  "Version": "2012-10-17",
  "Statement": [
    {
      "Effect": "Allow",
      "Action": "rekognition:DetectLabels",
      "Resource": "*"
    },
    {
      "Effect": "Allow",
      "Action": "s3:GetObject",
      "Resource": "arn:aws:s3:::<BUCKET>/*"
    }
  ]
}
```

### 3. Вызов DetectLabels под ролью

Открой CloudShell и выполни (подставь `<ACCOUNT_ID>` и `<BUCKET>`). Временные ключи роли живут только в окружении сессии, в коде и репозитории их нет.

```bash
export AWS_DEFAULT_REGION=eu-central-1
BUCKET=<BUCKET>
CREDS=$(aws sts assume-role --role-arn arn:aws:iam::<ACCOUNT_ID>:role/ind-rekog-role --role-session-name rekog-test --query Credentials --output json)
export AWS_ACCESS_KEY_ID=$(echo $CREDS | jq -r .AccessKeyId)
export AWS_SECRET_ACCESS_KEY=$(echo $CREDS | jq -r .SecretAccessKey)
export AWS_SESSION_TOKEN=$(echo $CREDS | jq -r .SessionToken)
aws sts get-caller-identity

aws rekognition detect-labels \
  --image "{\"S3Object\":{\"Bucket\":\"$BUCKET\",\"Name\":\"images.jpg\"}}" \
  --max-labels 10 --min-confidence 80 \
  --query 'Labels[].[Name,Confidence]' --output table
```

### 4. Проверки «что будет, если»

```bash
echo "=== 1. Неподдерживаемый формат (gif) ==="
aws rekognition detect-labels --image "{\"S3Object\":{\"Bucket\":\"$BUCKET\",\"Name\":\"mxj_files-seagull-27431_512.gif\"}}"

echo "=== 2. Файл 5.1 МБ через S3 ==="
aws rekognition detect-labels --image "{\"S3Object\":{\"Bucket\":\"$BUCKET\",\"Name\":\"kanenori-landscape-10551747.jpg\"}}" --max-labels 3 --query 'Labels[].Name'

echo "=== 3. Тот же файл байтами (лимит 5 МБ) ==="
aws s3 cp s3://$BUCKET/kanenori-landscape-10551747.jpg /tmp/big.jpg
aws rekognition detect-labels --image-bytes fileb:///tmp/big.jpg --max-labels 3

echo "=== 4. Нет прав (DetectText не разрешён ролью) ==="
aws rekognition detect-text --image "{\"S3Object\":{\"Bucket\":\"$BUCKET\",\"Name\":\"images.jpg\"}}"
```

### 5. Порог уверенности

```bash
for C in 50 80 95; do
  echo "=== min-confidence $C ==="
  aws rekognition detect-labels \
    --image "{\"S3Object\":{\"Bucket\":\"$BUCKET\",\"Name\":\"images.jpg\"}}" \
    --min-confidence $C \
    --query '[length(Labels), Labels[].Name]' --output json
done
```

### 6. DetectModerationLabels: нехватка прав и расширение политики

1. Вызови без права на действие (ожидается `AccessDeniedException`):

```bash
aws rekognition detect-moderation-labels \
  --image "{\"S3Object\":{\"Bucket\":\"$BUCKET\",\"Name\":\"images.jpg\"}}"
```

2. **IAM → Roles → `ind-rekog-role` → `ind-rekog-policy` → Edit → JSON**, замени `Action` у первого правила на список:

```json
"Action": [
  "rekognition:DetectLabels",
  "rekognition:DetectModerationLabels"
]
```

3. Сохрани, подожди около 10 секунд и повтори тот же вызов (новый `assume-role` не нужен).

## Проверка результата

| Шаг | Ожидаемый результат |
|---|---|
| `get-caller-identity` | В `Arn` есть `assumed-role/ind-rekog-role/rekog-test` |
| `detect-labels` для `images.jpg` | Таблица меток с уверенностью (например, Car, Wheel, Tire выше 99%) |
| Проверка 1 (gif) | `InvalidImageFormatException`: сервис принимает только JPG и PNG |
| Проверка 2 (5.1 МБ через S3) | Успех, метки возвращаются: для объекта в S3 лимит больше |
| Проверка 3 (те же байты) | `ValidationException`: длина байтов больше 5242880 (5 МБ) |
| Проверка 4 (`detect-text`) | `AccessDeniedException`: роль разрешает только `DetectLabels` |
| Шаг 5, порог 50 / 80 / 95 | Меток 15 / 10 / 7: чем выше порог, тем меньше меток, остаются самые общие |
| Шаг 6, до правки политики | `AccessDeniedException`: нет права `rekognition:DetectModerationLabels` |
| Шаг 6, после правки политики | Успех, `"ModerationLabels": []`: на обычном фото ничего неподобающего нет |

## Удаление ресурсов

Сначала сбрось ключи роли, иначе у неё не хватит прав на удаление:

```bash
unset AWS_ACCESS_KEY_ID AWS_SECRET_ACCESS_KEY AWS_SESSION_TOKEN
aws s3 rb s3://<BUCKET> --force
aws iam delete-role-policy --role-name ind-rekog-role --policy-name ind-rekog-policy
aws iam delete-role --role-name ind-rekog-role
```

Проверь, что бакет и роль исчезли из консоли. Других ресурсов практика не создаёт.
