# Arknights-ID

Terjemahan Bahasa Indonesia untuk story Arknights, dipakai sebagai sumber
story di fork [ArkArchive](https://github.com/horizonzzzz/ArkArchive).

## Isi repo ini

```
story/
  obt/
    main/
      level_st_17-01.txt   # Chapter 17, 17-1 "Breath of the Land" (Interlude)
```

File `.txt` di sini formatnya sama persis dengan file asli dari PRTS
(`torappu.prts.wiki/gamedata/latest/story/`): semua perintah seperti
`[Background(...)]`, `[Character(...)]`, `[Sticker(...)]` dipertahankan,
yang diterjemahkan hanya teks dialog, narasi, dan nama pembicara.

## Cara pakai di fork ArkArchive

Di fork ArkArchive, edit `lib/story_player/data/story_repository.dart`,
ganti `storyBase` menjadi:

```dart
static final storyBase = Uri.parse(
  'https://raw.githubusercontent.com/<username-kamu>/Arknights-ID/main/story/',
);
```

Story yang belum ada di repo ini akan otomatis fallback ke mirror asli
(`yuanyan3060/ArknightsGameResource`), jadi story lain tetap jalan
dalam bahasa aslinya.

## Status

- [x] 17-1 Breath of the Land — 302 scene (254 dialog + 48 narasi), selesai
- [ ] 17-2 dan seterusnya — belum

## Catatan

Proyek fan non-komersial. Arknights dan semua aset gamenya adalah
hak cipta Hypergryph.
