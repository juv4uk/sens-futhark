<!-- vyshnia-logo -->
<h5 align="center"><samp>
&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;,-.&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;<br>
&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;/&nbsp;&nbsp;,'&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;<br>
&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;/&nbsp;&nbsp;/&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;<br>
&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;.--'.-'&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;<br>
&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;/&nbsp;&nbsp;.&nbsp;&nbsp;\&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;<br>
&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;|&nbsp;&nbsp;'&nbsp;.&nbsp;&nbsp;|&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;<br>
&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;\&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;/&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;<br>
&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;`---'&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;<br>
&nbsp;.-~~~~~~~~~~~~~~~~~~~~~-.<br>
&nbsp;(&nbsp;&nbsp;~&nbsp;&nbsp;~&nbsp;&nbsp;~&nbsp;&nbsp;~&nbsp;&nbsp;~&nbsp;&nbsp;~&nbsp;&nbsp;~&nbsp;&nbsp;)<br>
&nbsp;`-.__.-~~-.__.-~~-.__.--'<br>
&nbsp;|&nbsp;&nbsp;*&nbsp;&nbsp;.&nbsp;&nbsp;*&nbsp;&nbsp;.&nbsp;&nbsp;*&nbsp;&nbsp;.&nbsp;&nbsp;*&nbsp;&nbsp;|<br>
&nbsp;|=======================|<br>
&nbsp;|&nbsp;&nbsp;.&nbsp;&nbsp;*&nbsp;&nbsp;.&nbsp;&nbsp;*&nbsp;&nbsp;.&nbsp;&nbsp;*&nbsp;&nbsp;.&nbsp;&nbsp;|<br>
&nbsp;|_______________________|
</samp></h5>

# sens-futhark

**Автор · Author:** [AHAPXICT](https://github.com/juv4uk)

**Виправлення атрибуції:** машина й програмний інструмент не є автором чи співавтором. Деталі та аудит історичних підписів: [AUTHORSHIP-CORRECTION.md](AUTHORSHIP-CORRECTION.md).

Експериментальний GPU host/backend для SENS через Futhark.

## Межа влади

`sens-futhark` є **execution substrate**, а не семантичною владою. Мова,
domains і semantic laws належать [`juv4uk/sens`](https://github.com/juv4uk/sens).
Backend отримує вже визначену identity `(domain, exact bits)` і не може
відновлювати значення з machine width, текстового імені чи legacy
`Sens8`/`Function8` table.

Це сховище досі використовує **історичний integration pin SENS Contract 11.6** (точний SHA та відкладене оновлення зафіксовані в [release/sens-source.pin](release/sens-source.pin) і [integration lock](integration/sens-execution-conformance.lock)). Лише в тому pinned-зрізі D1–D7 були current, а D8 — research/fail-closed. Це **не опис поточного стану мови SENS**: чинний upstream Contract 12.0 зберігає ратифіковані resident identities D1–D11 ([CURRENT.md](https://github.com/juv4uk/sens/blob/main/CURRENT.md)). `sens-futhark` ще не мігрував на цей контракт, тому його backend і далі fail-closed для D8; це локальна межа допуску backend, а не твердження, що D8 у поточному SENS залишається дослідницьким.
Однаковий payload у різних domains лишається різною identity.

## Канонічна мова (без GPU)

Pinned upstream + entrypoint — не друга реалізація:

```sh
bash tools/verify-sens-source-pin.sh
# vendor/sens @ SHA з release/sens-source.pin
make sens-cli ARGS='release/smoke/hello.lisp'
make sens-cli-parity
```

Деталі: [docs/sens-cli-entrypoint.uk.md](docs/sens-cli-entrypoint.uk.md), [docs/release-v0.1.uk.md](docs/release-v0.1.uk.md).

## Докази та межі

CUDA witness на self-hosted GTX 1050 Ti з CUDA 12.6 уже зафіксовано як
execution evidence. OpenCL loader на WSL2 наявний, але OpenCL platform
**відсутня** (`clGetPlatformIDs … -1001`), тому OpenCL не заявляється
робочим backend-ом. CPU self-comparison або synthetic fixture не є GPU parity.

## Чинна політика GitHub Actions

Автоматичні jobs мають використовувати лише **GitHub-hosted runners**.
Захист `hosted-runner-routing-policy.yml` перевіряє маршрут і відхиляє
`self-hosted` або непідтверджені `runs-on`. Історичні результати на
локальній GTX 1050 Ti збережені як архівні свідчення, але не є
підтвердженням GPU-доступності GitHub. Зелений структурний CI ≠ CUDA PASS;
пропущена апаратна перевірка має статус `UNVERIFIED`.

## Import і witness

Локальний CSV не є канонічним джерелом. `sens-futhark` приймає лише
versioned bundle від `juv4uk/sens` із source commit, contract version і
SHA-256 payload. До появи upstream export live import чесно заблокований;
`fixtures/example/` доводить тільки importer protocol.

```sh
make import-fixture SENS_FIXTURE_SOURCE=/шлях/до/sens-bundle
make witness-cpu
make witness-parity BACKEND_WITNESS=/шлях/до/backend-witness.txt
```

Відсутній fixture, runner або backend output є помилкою, не доказом
паритету. Деталі: [docs/integration-boundary.md](docs/integration-boundary.md).

## Guix

```sh
./guix/run dev -- python3 host/cpu_witness.py --self-test
./guix/run futhark -- make check-identity
```

Guix описує лише відтворюване CPU/import середовище. Futhark і CUDA на WSL є
optional host-provided capability; Guix profile не гарантує ні device, ні
semantic admission. Деталі: [guix/README.uk.md](guix/README.uk.md).

## Права та ВОЛЬНОСТІ

Авторська робота AHAPXICT у цьому репозиторії поширюється під [ВОЛЬНОСТЯМИ](LICENSE). Інструменти та системи, зокрема Futhark, компілятори, пакети й залежності, зберігають власні умови, notices і provenance.

Текст ВОЛЬНОСТЕЙ — коротке людяне формулювання свободи користуватися, вивчати, змінювати й творити нове, поважаючи волю інших та свободу наступників. Переваги — зрозумілість, взаємність, стислість, етичний акцент на більшій кількості можливостей і меншій залежності. Усе сказано в самому LICENSE; не приписуйте йому положень, яких у ньому немає.

Повні правила: [LICENSING-POLICY.md](https://github.com/juv4uk/pravda/blob/master/docs/LICENSING-POLICY.md).


## Ліцензія та походження

**Авторство.** Авторська робота в цьому репозиторії є виключно роботою AHAPXICT. Автор не дозволяє применшувати його внесок у розвиток наук і технологій або приписувати його роботу машині чи іншій людині.

**Authorship.** The authored work in this repository is solely the work of AHAPXICT. The author does not permit belittling this contribution to science and technology, or attributing the work to a machine or to another person.

Авторська робота AHAPXICT у цьому репозиторії — під **ВОЛЬНОСТЯМИ** ([LICENSE](LICENSE)). Чужі роботи, upstream, форки, vendor, submodule, SDK, залежності, дані, моделі, firmware та медіа зберігають власні ліцензії, права, attribution і NOTICE. Кореневий LICENSE не перелицензовує автоматично все дерево.

Переваги ВОЛЬНОСТЕЙ: свобода користування, вивчення, зміни й творення нового; взаємність волі; симетрія автора й користувача; недопущення влади над наступником; орієнтир на більше можливостей і меншу залежність; лаконічність і людська зрозумілість. Усе сказано в самому LICENSE.

Не називай текст ВОЛЬНОСТЕЙ MIT/GPL/Apache, copyleft, public domain, OSI-approved або стандартним SPDX ID. Не домислюй патентні права, warranties, liability, termination, sublicensing, source disclosure, share-alike чи галузеві заборони. Не переносити VEPL/HFL-чернетки в чинні умови. Не змінюй LICENSE без прямого рішення власника.



Повні правила для агентів, переваг і provenance: [політика ВОЛЬНОСТЕЙ](https://github.com/juv4uk/pravda/blob/master/docs/LICENSING-POLICY.md).

Історичні машинні записи авторства та співавторства в Git зафіксовані в [реєстрі корекцій атрибуції](https://github.com/juv4uk/pravda/blob/master/docs/AUTHORSHIP-CORRECTIONS-2026-12-23.md); ці записи не визнаються людським авторством.
