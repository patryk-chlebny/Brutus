BRUTUS v0.2

CO JUŻ DZIAŁA
- zadania, wydatki, notatki i zdrowie w pamięci lokalnej,
- opcjonalna synchronizacja przez Supabase,
- instalacja jako aplikacja PWA,
- przygotowanie do publikacji jako zwykła strona statyczna.

NAJPROSTSZE URUCHOMIENIE LOKALNE
Otwórz plik index.html. Dane zapiszą się lokalnie na tym urządzeniu.

PUBLIKACJA
Wgraj cały folder do hostingu statycznego (np. Vercel). Plik startowy to index.html.

SYNCHRONIZACJA
1. Utwórz projekt w Supabase.
2. W SQL Editor uruchom zawartość pliku supabase.sql.
3. Skopiuj Project URL oraz publishable/anon key.
4. W Brutusie: Profil -> Ustaw synchronizację.
5. Wklej dane, zapisz i odśwież.
6. Wyślij link logowania na swój e-mail i kliknij go.
7. Od tej pory dane są w chmurze oraz lokalnie.

WAŻNE
Nie wklejaj service_role key. Używaj wyłącznie publishable/anon key.
