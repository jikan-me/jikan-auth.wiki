## Getting Started
`composer require jikan-me/jikan`

## Initialization
```php
require_once __DIR__ . '/vendor/autoload.php';

$jikan = new \JikanAuth\Client\MalClient();
```
You can pass your own instance of Guzzle in `MalClient`, incase you're wanting to proxy your request.

## Methods

### Login
```php
$jikan->login(
    new \JikanAuth\Request\LoginRequest(
        'username',
        'password'
    )
);
```
***

### Anime List : Add
Add an anime to your list
```php
$jikan->addAnime(
    new \JikanAuth\Request\Anime\AnimeAddRequest(21, 1, 1, 1)
);
```
**Arguments respectively:** `anime ID (int)`, `status (int)`, `score (int) [1-10]`, `episodes watched (int)`


***

### Anime List : Edit
Edit an anime that's already on your list. You can use this to update the episode count for an anime.
```php
$jikan->editAnime(
    new \JikanAuth\Request\Anime\AnimeEditRequest(21, 1, 1, 5)
);
```
**Arguments respectively:** `anime ID (int)`, `status (int)`, `score (int) [1-10]`, `episodes watched (int)`


***

### Anime List : Delete
Remove an anime from your list.
```php
$jikan->deleteAnime(
    new \JikanAuth\Request\Anime\AnimeDeleteRequest(21)
);
```
**Arguments respectively:** `anime ID (int)`


***

