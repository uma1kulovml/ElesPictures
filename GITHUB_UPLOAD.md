# GitHub'ка жүктөө инструкциясы

## Кадам 1: Git репозиториясын инициализациялоо

Терминалда (PowerShell же Command Prompt) проект папкасында төмөнкү команданы чыгарыңыз:

```bash
git init
```

## Кадам 2: Файлдарды кошуу

Бардык файлдарды git'ке кошуу:

```bash
git add .
```

## Кадам 3: Commit кылуу

Файлдарды commit кылуу:

```bash
git commit -m "Initial commit: ELES PICTURES website"
```

## Кадам 4: GitHub'та репозиторий түзүү

1. GitHub.com'го кириңиз (же аккаунт түзүңүз)
2. Оң жактагы "+" баскычты басып, "New repository" тандаңыз
3. Репозиториянын атын киргизиңиз (мисалы: "eles-pictures")
4. "Create repository" баскычын басыңыз

## Кадам 5: Remote кошуу

GitHub'та репозиторий түзгөндөн кийин, ал сизге URL берет. Ошол URL'ди колдонуңуз:

```bash
git remote add origin https://github.com/YOUR_USERNAME/eles-pictures.git
```

**ЭСКЕРТҮҮ:** `YOUR_USERNAME` ордуна өз GitHub username'иңизди жазыңыз.

## Кадам 6: Файлдарды жүктөө

```bash
git branch -M main
git push -u origin main
```

Эгерде сизден username жана password сураса:
- Username: GitHub username'иңиз
- Password: GitHub Personal Access Token (эмес, пароль!)

### Personal Access Token түзүү (эгерде керек болсо):

1. GitHub.com → Settings → Developer settings → Personal access tokens → Tokens (classic)
2. "Generate new token" баскычын басыңыз
3. "repo" checkbox'ын белгилеңиз
4. "Generate token" баскычын басыңыз
5. Токенди көчүрүп сактаңыз (бир жолу гана көрсөтүлөт!)

## Бардык командалар бир жолу:

```bash
git init
git add .
git commit -m "Initial commit: ELES PICTURES website"
git branch -M main
git remote add origin https://github.com/YOUR_USERNAME/eles-pictures.git
git push -u origin main
```

## Эгерде файлдарды жаңылоо керек болсо:

Кийинки жолу файлдарды өзгөрткөндөн кийин:

```bash
git add .
git commit -m "Update: improved mobile responsiveness and design"
git push
```

## Альтернатива: GitHub Desktop колдонуу

Эгерде командалар менен иштөө кыйын болсо, GitHub Desktop программасын жүктөп алып, анда:
1. File → Add Local Repository
2. Сиздин проект папкасын тандаңыз
3. "Publish repository" баскычын басыңыз

