**In short:** an account stays "Limit hit" after you sign it in as another Claude login, so LPM keeps skipping an account that has plenty left. The limit stop now remembers which login hit it and ends when the login changes. The details are in Russian below.

## Что видит человек

1. В LPM есть аккаунты A и B, включено Switch accounts automatically → Switch on its own.
2. Аккаунт B доходит до недельного лимита. LPM запоминает: не трогать B до сброса.
3. В том же аккаунте B человек входит под другим логином Claude: кнопкой Sign in или командой `/login` внутри вкладки.
4. В боковой панели у B теперь почти 0 %, места много.
5. Но в Settings у B по-прежнему «Limit hit», у остановившейся вкладки написано «Every account is at a limit», а автоматическое переключение обходит B, пока не пройдёт недельный сброс **старого** логина.

Так было у меня на 0.8.1: запись о лимите у B кончалась в ту же секунду, что и недельный лимит другого логина, который был в B раньше. Сам B в это время показывал 5 % недели.

## Причина

Запись о лимите хранится по id аккаунта в LPM и не помнит, какой логин Claude в него упёрся (адреса по `main`, dd651c49):

- пишет `claude_limit_hits.rs:235` (`record`);
- читает `claude_pool_members.rs:146` и `:155` (`stopped_until`);
- по ней пропускает аккаунт `claude_pool_pick.rs:151` (`Skip::Hit`);
- раньше срока её стирает только удаление аккаунта (`claude_pool_store.rs:146`).

Проценты расхода при смене логина LPM уже сбрасывает: `agent_limits_login.rs:36` (`drop_switched`). Поэтому панель показывает правду, а выбор аккаунта идёт по старой записи.

## Что сделано

- В `Block` добавлено поле `identity`: логин, который упёрся в лимит. Сейчас в аккаунте другой логин — запись не действует.
- Сравнение то же, что у процентов: `agent_limits_login::switched`.
- Hold не меняется: он стоит, пока человек сам не включит переключение обратно.
- Старые записи без `identity` действуют, как раньше, до своего срока.

Три файла, +42 −1.

## Как проверить

- `cargo test --lib claude_pool_store` в `desktop/frontend/src-tauri`. Новый тест: `a_limit_ends_with_the_login_that_hit_it_but_a_hold_does_not`.
- Руками: дождаться «Limit hit» у аккаунта и войти в него под другим логином. «Limit hit» должно исчезнуть, автоматическое переключение снова берёт этот аккаунт.

## ⚠️ Что не проверено

**Правка не собиралась и тесты Rust не запускались:** на моём Mac нет Rust. Код прочитан глазами. Нужны ваши проверки: `cargo test`, `rustfmt`, Windows и `headless`. Ни на одной системе в живом приложении правка не запускалась.
