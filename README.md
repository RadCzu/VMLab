1. Co pobrać przed zajęciami
Krok 1: Oracle VirtualBoxSkąd: Oficjalna strona pobierania VirtualBoxa 
([https://www.virtualbox.org/wiki/Downloads](https://www.virtualbox.org/wiki/Downloads)).
Co wybrać: Paczkę instalacyjną zgodną z twoim systemem.

Krok 2: Obraz Linuksa
Skąd: Oficjalna strona Ubuntu Desktop ([https://ubuntu.com/download/desktop](https://ubuntu.com/download/desktop)).


Krok 3: Obraz Windowsa:
Windows 11 ([https://www.microsoft.com/pl-pl/software-download/windows11](https://www.microsoft.com/pl-pl/software-download/windows11)) 
lub strona obrazu ISO Windows 10 ([https://www.microsoft.com/pl-pl/software-download/windows10iso](https://www.microsoft.com/pl-pl/software-download/windows10iso)).   

Uwaga praktyczna: Instalacja nowszego Windowsa w maszynie wirtualnej zajmuje więcej czasu i zasobów (RAM, miejsce na dysku) niż lekki test Linuksa – najlepiej mieć obraz gotowy wcześniej na dysku.

Krok 4 (opcjonalne): Windows XP
([https://massgrave.dev/windows_xp_links](https://massgrave.dev/windows_xp_links))


Zadanie A: Przeniesienie pliku z maszyny głównej (hosta) do maszyny wirtualnej (gościa)
W VirtualBoxie są dwa główne sposoby (w zależności od tego, czy w gościu działają Guest Additions):

Sposób 1: Folder współdzielony (najbardziej niezawodny i systemowy):

W VirtualBoxie wejdź w Ustawienia maszyny → Foldery współdzielone i dodaj wybrany folder z komputera głównego (np. VM_wymiana).
Włącz Automatyczne montowanie (i opcjonalnie Stałe).

W systemie gościa znajdź ten folder i skopiuj plik na dysk maszyny wirtualnej (w Linuksie zwykle pojawia się w katalogach podłączonych zasobów/mediów lub trzeba go zamontować mount -t vboxsf, w Windowsie widać go w Eksploratorze plików w Sieci / jako dysk).

Sposób 2: Przeciągnij i upuść (Drag & Drop):
W Ustawieniach maszyny → Ogólne → Zaawansowane ustaw Przeciągnij i upuść na Dwukierunkowo (lub Z hosta do gościa).
Wymaga zainstalowanych Guest Additions w systemie gościa – jeśli nie działa od strzała, folder współdzielony (Sposób 1) załatwia sprawę bez walki z dodatkami.

Zadanie B: Odblokowanie kopiowania tekstu między hostem a maszyną wirtualną
Co włączyć w VirtualBoxie:
Wejdź w Ustawienia maszyny → Ogólne → Zaawansowane.
Zmień Współdzielony schowek na Dwukierunkowo (lub Z hosta do gościa, jeśli ma lecieć tylko w jedną stronę).

Ważny haczyk: Sam przełącznik w VirtualBoxie to połowa sukcesu – w systemie gościa muszą być zainstalowane Guest Additions (Urządzenia → Zainstaluj dodatek „Guest Additions”...). Na świeżym Linuksie bez tego schowek często nie działa.

Zadanie C: Instalacja Pythona na Linuksie i odpalenie skryptu
Otwórz terminal w maszynie z Linuksem.
Sprawdź, czy Python już jest:

python3 --version
Jeśli nie ma lub chcesz doinstalować (na Ubuntu/Debianie):

sudo apt update && sudo apt install -y python3
Utwórz prosty skrypt (np. test_vm.py):

cat << 'EOF' > test_vm.py
import platform

print("System gościa:", platform.system(), platform.release())
print("Działa w maszynie wirtualnej!")

Uruchom skrypt:
python3 test_vm.py
