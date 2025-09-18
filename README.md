#include <iostream>
#include <fstream>
#include <string>
#include <vector>
#include <ctime>
#include <sstream>
#include <iomanip>
#include <algorithm>

using namespace std;

const string FILENAME = "notes.enc";

// Caesar cipher: shift letters by key (only A-Z, a-z). Other chars left unchanged.
string caesarEncrypt(const string &text, int key) {
    string out = text;
    key = ((key % 26) + 26) % 26;
    for (size_t i = 0; i < out.size(); ++i) {
        char c = out[i];
        if (c >= 'A' && c <= 'Z') {
            out[i] = char('A' + (c - 'A' + key) % 26);
        } else if (c >= 'a' && c <= 'z') {
            out[i] = char('a' + (c - 'a' + key) % 26);
        } // non-alpha chars unchanged
    }
    return out;
}

string caesarDecrypt(const string &text, int key) {
    return caesarEncrypt(text, -key);
}

// get current timestamp as string
string nowTimestamp() {
    auto t = time(nullptr);
    tm tmv;
#if defined(_WIN32) || defined(_WIN64)
    localtime_s(&tmv, &t);
#else
    localtime_r(&t, &tmv);
#endif
    ostringstream ss;
    ss << put_time(&tmv, "%Y-%m-%d %H:%M:%S");
    return ss.str();
}

// Save one encrypted record line to file. We'll store as:
// <timestamp>\t<encrypted_text>
bool appendEncryptedNote(const string &encryptedLine) {
    ofstream ofs(FILENAME, ios::app);
    if (!ofs) return false;
    ofs << encryptedLine << '\n';
    return true;
}

// Read all encrypted lines (raw) from file
vector<string> readAllEncryptedLines() {
    vector<string> lines;
    ifstream ifs(FILENAME);
    if (!ifs) return lines;
    string line;
    while (getline(ifs, line)) lines.push_back(line);
    return lines;
}

// Overwrite all encrypted lines (used for delete / clear)
bool writeAllEncryptedLines(const vector<string> &lines) {
    ofstream ofs(FILENAME, ios::trunc);
    if (!ofs) return false;
    for (const auto &l : lines) ofs << l << '\n';
    return true;
}

// Parse a stored line into timestamp and encrypted text
pair<string,string> parseStoredLine(const string &line) {
    // expecting: timestamp<TAB>encrypted_text
    size_t pos = line.find('\t');
    if (pos == string::npos) {
        return {"", line}; // no timestamp
    }
    return { line.substr(0, pos), line.substr(pos + 1) };
}

void addNoteInteractive(int key) {
    cout << "\nNotunu yaz (bitirmek için boş satır + Enter):\n";
    string note;
    // Read until an empty line entered
    vector<string> lines;
    while (true) {
        string tmp;
        getline(cin, tmp);
        if (tmp.empty()) break;
        lines.push_back(tmp);
    }
    if (lines.empty()) {
        cout << "Hiçbir not girilmedi. Ana menüye dönülüyor.\n";
        return;
    }
    // Join lines with '\n' so we can preserve multi-line notes
    ostringstream oss;
    for (size_t i=0;i<lines.size();++i) {
        oss << lines[i];
        if (i+1<lines.size()) oss << "\\n"; // store newline as literal sequence to keep single-line file
    }
    note = oss.str();

    // add timestamp
    string ts = nowTimestamp();
    string encrypted = caesarEncrypt(note, key);
    string stored = ts + "\t" + encrypted;
    if (appendEncryptedNote(stored)) {
        cout << "Not eklendi ve şifrelendi.\n";
    } else {
        cout << "Dosyaya yazma hatası!\n";
    }
}

void listNotesInteractive(int key) {
    auto lines = readAllEncryptedLines();
    if (lines.empty()) {
        cout << "\nDosyada hiç not yok.\n";
        return;
    }
    cout << "\nKayitli notlar:\n\n";
    for (size_t i=0;i<lines.size();++i) {
        auto [ts, enc] = parseStoredLine(lines[i]);
        string dec = caesarDecrypt(enc, key);
        // restore \n sequences to real newlines for display
        size_t pos = 0;
        string display;
        while ((pos = dec.find("\\n")) != string::npos) {
            display += dec.substr(0, pos) + '\n';
            dec.erase(0, pos + 2);
        }
        display += dec;
        cout << "[" << (i+1) << "] " << (ts.empty() ? "" : (ts + " - ")) << "\n";
        cout << display << "\n";
        cout << "----------------------------------------\n";
    }
}

void deleteNoteInteractive(int key) {
    auto lines = readAllEncryptedLines();
    if (lines.empty()) {
        cout << "Dosyada silinecek not yok.\n";
        return;
    }
    cout << "Silmek istediğin notun numarasını gir (iptal için 0): ";
    int idx; if (!(cin >> idx)) { cin.clear(); string s; getline(cin,s); cout<<"Geçersiz giriş.\n"; return; }
    getline(cin, std::string()); // consume newline
    if (idx <= 0) { cout << "İptal edildi.\n"; return; }
    if (idx > (int)lines.size()) { cout << "Geçersiz numara.\n"; return; }
    lines.erase(lines.begin() + (idx-1));
    if (writeAllEncryptedLines(lines)) cout << "Not silindi.\n"; else cout << "Dosyaya yazma hatası!\n";
}

void clearAllInteractive() {
    cout << "Tüm notlar silinecek. Emin misiniz? (e/h): ";
    char c; cin >> c; getline(cin, string());
    if (c == 'e' || c == 'E' || c == 'y' || c == 'Y') {
        if (writeAllEncryptedLines(vector<string>())) cout << "Tüm notlar silindi.\n"; else cout << "Hata oluştu.\n";
    } else cout << "İptal.\n";
}

void searchByNameOrCategory(int key) {
    auto lines = readAllEncryptedLines();
    if (lines.empty()) { cout << "Dosyada not yok.\n"; return; }
    cout << "Arama terimini gir (isim/kategori ya da içerik parçası): ";
    string term; getline(cin, term);
    if (term.empty()) { cout << "Boş arama, iptal.\n"; return; }
    cout << "\nArama sonuçları:\n";
    bool found=false;
    for (size_t i=0;i<lines.size();++i) {
        auto [ts, enc] = parseStoredLine(lines[i]);
        string dec = caesarDecrypt(enc, key);
        string decLower = dec; transform(decLower.begin(), decLower.end(), decLower.begin(), ::tolower);
        string termLower = term; transform(termLower.begin(), termLower.end(), termLower.begin(), ::tolower);
        if (decLower.find(termLower) != string::npos) {
            found = true;
            cout << "[" << (i+1) << "] " << (ts.empty() ? "" : (ts + " - ")) << "\n";
            // show a short preview (first 200 chars)
            string display = dec;
            size_t pos = display.find("\\n");
            if (pos != string::npos) display = display.substr(0,pos);
            if (display.size() > 200) display = display.substr(0,200) + "...";
            cout << display << "\n----------------------------------\n";
        }
    }
    if (!found) cout << "Eşleşme bulunamadı.\n";
}

void changeKeyInteractive(int &key) {
    cout << "Mevcut anahtar (shift): " << key << "\nYeni anahtar (0-25) gir: ";
    int k; if (!(cin >> k)) { cin.clear(); string s; getline(cin,s); cout<<"Geçersiz giriş.\n"; return; }
    getline(cin, string());
    k = ((k % 26) + 26) % 26;
    key = k;
    cout << "Anahtar güncellendi: " << key << "\n";
}

void showMenu() {
    cout << "\n==== Şifreli Not Defteri ====\n";
    cout << "1) Not ekle\n";
    cout << "2) Tüm notları göster\n";
    cout << "3) Not sil (numara ile)\n";
    cout << "4) Tüm notları temizle\n";
    cout << "5) Ara (içerikte arama)\n";
    cout << "6) Anahtarı değiştir (Caesar shift)\n";
    cout << "0) Çıkış\n";
    cout << "Seçiminiz: ";
}

int main() {
    ios::sync_with_stdio(false);
    cin.tie(nullptr);

    int key = 3; // default shift
    cout << "Basit Şifreli Not Defteri (Caesar Cipher). Varsayılan anahtar: 3\n";
    cout << "Kayıt dosyası: " << FILENAME << "\n";

    while (true) {
        showMenu();
        int choice;
        if (!(cin >> choice)) {
            cin.clear();
            string tmp; getline(cin,tmp);
            cout << "Geçersiz seçim.\n";
            continue;
        }
        getline(cin, string()); // consume newline after int
        switch (choice) {
            case 1:
                addNoteInteractive(key);
                break;
            case 2:
                listNotesInteractive(key);
                break;
            case 3:
                deleteNoteInteractive(key);
                break;
            case 4:
                clearAllInteractive();
                break;
            case 5:
                searchByNameOrCategory(key);
                break;
            case 6:
                changeKeyInteractive(key);
                break;
            case 0:
                cout << "Çıkılıyor. Güle güle!\n";
                return 0;
            default:
                cout << "Bilinmeyen seçenek.\n";
        }
    }

    return 0;
}
