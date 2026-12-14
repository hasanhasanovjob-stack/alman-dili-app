# Alman dili B1 yolu

Hasan, Nurlan və dostlarının birlikdə alman dilini A1-dən B1 səviyyəsinə qədər öyrəndiyi tətbiq.

**Canlı versiya (Claude-da):** https://claude.ai/artifact/64BqZUfzZnDubh3cBiM2XV

## Tətbiqdə nə var

- **Yol xəritəsi:** 24 dərs (1–8 A1, 9–16 A2, 17–24 B1). Hazırda 1–4-cü dərslər tam hazırdır.
- **Dərs:** sözlər (səsli), qrammatika, dialoq, danışıq tapşırıqları, test (70%-dən yuxarı nəticə dərsi bitirir).
- **Gündəlik:** hər gün üçün 4 tapşırıq və söz kartları.
- **Komanda:** kimin neçə dərs bitirdiyi və neçə XP-si olduğu.
- **B1 imtahanı:** Goethe B1 modulları və hazırlıq planı.

## Fayllar

| Fayl | Nə üçündür |
|---|---|
| `index.html` | Bütün tətbiq: HTML (quruluş), CSS (görünüş), JavaScript (məntiq) |
| `README.md` | Bu izah |

`index.html` faylının içində:

- `LESSONS`: 24 dərsin siyahısı.
- `C`: hazır dərslərin məzmunu (sözlər, qrammatika, dialoq, test). Yeni dərs əlavə etmək üçün buraya yeni nömrə ilə hissə yazılır.
- `EXAM`, `PLAN`: imtahan bölməsinin mətni.

## Claude-dan asılı hissələr

Tətbiq Claude-un 4 xidmətindən istifadə edir: `db` (bulud yaddaşı), `user` (kim daxil olub), `tts` (almanca səsləndirmə), `desktop` (kompüterə quraşdırma).
Faylı Claude-dan kənarda brauzerdə açsan, dərslər və testlər işləyir, amma bu 4 xidmət işləmir: irəliləyiş yalnız həmin brauzerdə saxlanır.

## Qeyd

Aslan Məmmədzadənin "Speak One Day" kursunun dərs siyahısı açıq mənbədə tapılmadı, 24 dərslik struktur ona görə ayrıca qurulub. Kursun dərs adları əldə olunsa, struktur ona uyğunlaşdırılacaq.
