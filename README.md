// KAREZ-26: Water for the Quetta Valley
// Student: Mariam Asif, CMS ID 601024
#include <iostream>
#include <iomanip>
using namespace std;

//__________ Constants __________
const long long MODG = 2147483647LL;  // generator modulus
const long long MODS = 1000000007LL;  // signature and hash modulus
const long long MODW = 1000003LL;     // walk count modulus
const int MAXN = 20, MAXM = 16, MR = 30, MC = 30, MAXB = 900;
const int MNR = 10, MAXP = 45, MAXW = 12, REPMAX = 1000;
const int PN = 0, PPCT = 1, PVAR = 2, PM = 3, PQ = 4, PR = 5, PC = 6;
const int PSM = 7, PDIR = 8, PKW = 9, PKB = 10, PNR = 11, PK = 12;
const char TYPECH[5] = {'?', 'H', 'S', 'R', 'F'};
const int SIZELO[5] = {0, 50, 200, 300, 5};
const int SIZEHI[5] = {0, 400, 1500, 6000, 60};
const int UNIT[5] = {0, 120, 20, 75, 3000};
const int DR[4] = {-1, 0, 1, 0};
const int DC[4] = {0, 1, 0, -1};
const int ORD[8][4] = {{0, 1, 2, 3}, {1, 2, 3, 0}, {2, 3, 0, 1}, {3, 0, 1, 2},
                       {0, 3, 2, 1}, {3, 2, 1, 0}, {2, 1, 0, 3}, {1, 0, 3, 2}};
const char CMDS[15][10] = {"ID", "PARAMS", "PEOPLE", "SHARE", "TANKER", "MAP", "PIPES",
                           "REPORT", "FIND", "TESTMAP", "TESTPIPES", "ALL", "SIGN", "HELP", "QUIT"};

//__________ Text Functions __________
// textLength: counts the characters. input: text t. output: the length of t.
int textLength(const char t[]) {
    int n = 0;
    while (t[n] != '\0') n++;
    return n;
}
// textCompare: compares two texts. input: a, b. output: 0 if equal, < 0 if a comes first, > 0 if b comes first.
int textCompare(const char a[], const char b[]) {
    int i = 0;
    while (a[i] != '\0' && a[i] == b[i]) i++;
    return (int)a[i] - (int)b[i];
}
// textCopy: copies one text. input: src. output: dst holds the same text.
void textCopy(char dst[], const char src[]) {
    int i = 0;
    for (; src[i] != '\0'; i++) dst[i] = src[i];
    dst[i] = '\0';
}
// toCapital: changes small letters to capital letters. input and output: text t.
void toCapital(char t[]) {
    for (int i = 0; t[i] != '\0'; i++)
        if (t[i] >= 'a' && t[i] <= 'z') t[i] = (char)(t[i] - 'a' + 'A');
}
// splitWords: splits a line at spaces. input: line. output: words, returns the number of words.
int splitWords(const char line[], char words[][101]) {
    int count = 0, i = 0;
    while (line[i] != '\0' && count < MAXW) {
        while (line[i] == ' ' || line[i] == '\t' || line[i] == '\r') i++;
        if (line[i] == '\0') break;
        int k = 0;
        while (line[i] != '\0' && line[i] != ' ' && line[i] != '\t' && line[i] != '\r')
            words[count][k++] = line[i++];
        words[count][k] = '\0';
        count++;
    }
    return count;
}
// textToNumber: changes digits to a number. input: t. output: value, returns false if not 1 to 9 digits.
bool textToNumber(const char t[], long long &value) {
    int len = textLength(t);
    if (len == 0 || len > 9) return false;
    value = 0;
    for (int i = 0; i < len; i++) {
        if (t[i] < '0' || t[i] > '9') return false;
        value = value * 10 + (t[i] - '0');
    }
    return true;
}

//__________ Part 0: Personal Data __________
// nextRandom: one step of the generator. input: state. output: new state (also returned).
long long nextRandom(long long &state) {
    state = (state * 48271) % MODG;
    return state;
}
// rnd: random number from lo to hi. input: state, lo, hi. output: the number, state is changed.
int rnd(long long &state, int lo, int hi) {
    return lo + (int)(nextRandom(state) % (hi - lo + 1));
}
// startPart: starts the generator for part p with 10 warm-up steps. input: id, p. output: state.
void startPart(long long &state, long long id, int p) {
    state = id * 10 + p;
    for (int i = 0; i < 10; i++) nextRandom(state);
}
// sigAdd: adds x to a signature. input: s, x. output: s = (s * 31 + x) % MODS.
void sigAdd(long long &s, long long x) {
    s = (s * 31 + x) % MODS;
}
// myAbs: absolute value. input: x. output: x without its minus sign.
int myAbs(int x) {
    return x < 0 ? -x : x;
}
// makeParams: computes the 13 personal parameters. input: id. output: p[0] to p[12].
void makeParams(long long id, int p[]) {
    p[PN] = 12 + id % 7;              p[PPCT] = 40 + id % 31;          p[PVAR] = id % 2;
    p[PM] = 10 + id % 6;              p[PQ] = 12000 + 500 * (id % 13); p[PR] = 12 + id % 5;
    p[PC] = 16 + (id / 10) % 7;       p[PSM] = 5 + (id / 100) % 3;     p[PDIR] = id % 8;
    p[PKW] = 2 + (id / 1000) % 3;     p[PKB] = 3 + (id / 10000) % 4;   p[PNR] = 6 + (id / 7) % 3;
    p[PK] = 20 + id % 11;
}
// part0: prints the parameters if show is true. input: id, show. output: returns the P0 signature.
long long part0(long long id, bool show) {
    const char names[13][4] = {"N", "PCT", "VAR", "M", "Q", "R", "C", "SM", "DIR", "KW", "KB", "NR", "K"};
    int p[13];
    long long s = 0;
    makeParams(id, p);
    if (show)
        cout << "\n========== PART 0: PERSONAL DATA ==========\nID = "
             << setfill('0') << setw(6) << id << setfill(' ') << "\n";
    for (int i = 0; i < 13; i++) {
        sigAdd(s, p[i]);
        if (show) cout << setw(4) << names[i] << " = " << p[i] << "\n";
    }
    if (show) cout << "P0 SIGNATURE = " << s << "\n";
    return s;
}

//__________ Part 1: The People of the Valley __________
// makeCode: draws one code like KD-417. input: state. output: code (7 characters with '\0').
void makeCode(long long &st, char code[]) {
    code[0] = (char)('A' + rnd(st, 0, 25));
    code[1] = (char)('A' + rnd(st, 0, 25));
    int num = rnd(st, 100, 999);
    code[2] = '-';
    code[3] = (char)('0' + num / 100);
    code[4] = (char)('0' + num / 10 % 10);
    code[5] = (char)('0' + num % 10);
    code[6] = '\0';
}
// makePeople: creates the n mohallas. input: id, n. output: type, size, code, lr, lc, dem of each.
void makePeople(long long id, int n, int type[], int size[], char code[][7], int lr[], int lc[], long long dem[]) {
    long long st;
    startPart(st, id, 1);
    for (int i = 0; i < n; i++) {
        int t = rnd(st, 1, 100);
        if (t <= 8) type[i] = 1;
        else if (t <= 20) type[i] = 2;
        else if (t <= 40) type[i] = 4;
        else type[i] = 3;
        size[i] = rnd(st, SIZELO[type[i]], SIZEHI[type[i]]);
        bool used;
        do {
            makeCode(st, code[i]);
            used = false;
            for (int j = 0; j < i; j++)
                if (textCompare(code[j], code[i]) == 0) used = true;
        } while (used);
        lr[i] = rnd(st, 0, 99);
        lc[i] = rnd(st, 0, 99);
        dem[i] = (long long)size[i] * UNIT[type[i]];
    }
}
// sumArray: adds all values. input: a, n. output: the total.
long long sumArray(long long a[], int n) {
    long long s = 0;
    for (int i = 0; i < n; i++) s += a[i];
    return s;
}
// printPeople: prints the mohalla table and the totals of each type. input: all mohalla arrays. output: none.
void printPeople(int n, int type[], int size[], char code[][7], int lr[], int lc[], long long dem[]) {
    cout << setw(4) << "No" << setw(8) << "Code" << setw(6) << "Type" << setw(7) << "Size"
         << setw(10) << "Demand" << "  Location\n";
    for (int i = 0; i < n; i++)
        cout << setw(4) << i + 1 << setw(8) << code[i] << setw(6) << TYPECH[type[i]] << setw(7) << size[i]
             << setw(10) << dem[i] << "  (" << lr[i] << ", " << lc[i] << ")\n";
    for (int t = 1; t <= 4; t++) {
        int cnt = 0;
        long long tot = 0;
        for (int i = 0; i < n; i++)
            if (type[i] == t) { cnt++; tot += dem[i]; }
        cout << "Type " << TYPECH[t] << ": " << cnt << " mohallas, demand " << tot << "\n";
    }
}
// part1: makes and prints (if show) the mohallas. input: id, show. output: returns the P1 signature.
long long part1(long long id, bool show) {
    int p[13], type[MAXN], size[MAXN], lr[MAXN], lc[MAXN];
    char code[MAXN][7];
    long long dem[MAXN], s = 0;
    makeParams(id, p);
    int n = p[PN];
    makePeople(id, n, type, size, code, lr, lc, dem);
    long long D = sumArray(dem, n);
    for (int i = 0; i < n; i++) {
        sigAdd(s, type[i]); sigAdd(s, size[i]);
        for (int k = 0; k < 6; k++) sigAdd(s, (int)code[i][k]);
        sigAdd(s, lr[i]); sigAdd(s, lc[i]); sigAdd(s, dem[i]);
    }
    sigAdd(s, D);
    if (show) {
        cout << "\n========== PART 1: THE PEOPLE OF THE VALLEY ==========\n";
        printPeople(n, type, size, code, lr, lc, dem);
        cout << "Total demand D = " << D << "\nP1 SIGNATURE = " << s << "\n";
    }
    return s;
}

//__________ Part 2: Sharing the Water Fairly __________
// servedBefore: Policy A order rule. input: mohallas x, y, type, dem, var. output: true if x is served first.
bool servedBefore(int x, int y, int type[], long long dem[], int var) {
    if (type[x] != type[y]) return type[x] < type[y];
    if (dem[x] != dem[y]) return var == 0 ? dem[x] < dem[y] : dem[x] > dem[y];
    return x < y;
}
// sortOrder: insertion sort of mohalla numbers by the Policy A rule. input: n, type, dem, var. output: order.
void sortOrder(int order[], int n, int type[], long long dem[], int var) {
    for (int i = 0; i < n; i++) order[i] = i;
    for (int i = 1; i < n; i++) {
        int key = order[i], j = i - 1;
        while (j >= 0 && servedBefore(key, order[j], type, dem, var)) { order[j + 1] = order[j]; j--; }
        order[j + 1] = key;
    }
}
// policyA: serves the mohallas fully in order until the water ends. input: order, n, dem, v. output: a.
void policyA(int order[], int n, long long dem[], long long v, long long a[]) {
    long long left = v;
    for (int k = 0; k < n; k++) { int i = order[k]; a[i] = dem[i] <= left ? dem[i] : left; left -= a[i]; }
}
// policyB: shares w by largest remainders between the mohallas in ids. input: ids, cnt, dem, w. output: a.
void policyB(int ids[], int cnt, long long dem[], long long w, long long a[]) {
    long long sumD = 0, given = 0, rem[MAXN];
    bool got[MAXN];
    for (int k = 0; k < cnt; k++) sumD += dem[ids[k]];
    for (int k = 0; k < cnt; k++) {
        a[ids[k]] = w * dem[ids[k]] / sumD;
        rem[k] = w * dem[ids[k]] % sumD;
        given += a[ids[k]];
        got[k] = false;
    }
    for (long long t = 0; t < w - given; t++) {
        int best = -1;
        for (int k = 0; k < cnt; k++)
            if (!got[k] && (best == -1 || rem[k] > rem[best])) best = k;
        got[best] = true;
        a[ids[best]]++;
    }
}
// policyC: H and S get full demand first, the rest is shared by Policy B. input: n, type, dem, v. output: a.
void policyC(int n, int type[], long long dem[], long long v, long long a[]) {
    int ess[MAXN], oth[MAXN], ne = 0, no = 0;
    long long sumE = 0;
    for (int i = 0; i < n; i++) {
        a[i] = 0;
        if (type[i] <= 2) { ess[ne++] = i; sumE += dem[i]; } else
            oth[no++] = i;
    }
    if (sumE > v) { policyB(ess, ne, dem, v, a); return; }
    for (int k = 0; k < ne; k++) a[ess[k]] = dem[ess[k]];
    if (no > 0) policyB(oth, no, dem, v - sumE, a);
}
// measures: FULL, ZERO, MIN% and AVG% of one policy. input: a, dem, n. output: m[0] to m[3].
void measures(long long a[], long long dem[], int n, long long m[]) {
    long long full = 0, zero = 0, minp = -1, sum = 0;
    for (int i = 0; i < n; i++) {
        long long pct = a[i] * 100 / dem[i];
        if (a[i] == dem[i]) full++;
        if (a[i] == 0) zero++;
        if (minp == -1 || pct < minp) minp = pct;
        sum += pct;
    }
    m[0] = full; m[1] = zero; m[2] = minp; m[3] = sum / n;
}
// sortValues: insertion sort from small to large. input and output: v, n.
void sortValues(long long v[], int n) {
    for (int i = 1; i < n; i++) {
        long long key = v[i];
        int j = i - 1;
        while (j >= 0 && v[j] > key) { v[j + 1] = v[j]; j--; }
        v[j + 1] = key;
    }
}
// binaryCount: binary search, how many values are <= x. input: sorted v, n, x. output: answer, comps.
int binaryCount(long long v[], int n, long long x, int &comps) {
    int lo = 0, hi = n;
    comps = 0;
    while (lo < hi) {
        int mid = (lo + hi) / 2;
        comps++;
        if (v[mid] <= x) lo = mid + 1;
        else hi = mid;
    }
    return lo;
}
// linearCount: linear search, how many values are <= x. input: sorted v, n, x. output: answer, comps.
int linearCount(long long v[], int n, long long x, int &comps) {
    int pos = 0;
    comps = 0;
    while (pos < n) {
        comps++;
        if (v[pos] > x) break;
        pos++;
    }
    return pos;
}
// searchPart: both searches for X1, X2, X3. input: dem, n, v, show, s. output: returns the new signature.
long long searchPart(long long dem[], int n, long long v, bool show, long long s) {
    long long sorted[MAXN], xs[3] = {v / n, 50000, 250000};
    for (int i = 0; i < n; i++) sorted[i] = dem[i];
    sortValues(sorted, n);
    for (int k = 0; k < 3; k++) {
        int cb, cl;
        int ab = binaryCount(sorted, n, xs[k], cb);
        int al = linearCount(sorted, n, xs[k], cl);
        sigAdd(s, xs[k]); sigAdd(s, ab); sigAdd(s, cb); sigAdd(s, cl);
        if (show)
            cout << "X" << k + 1 << " = " << xs[k] << ": binary answer " << ab << " (" << cb
                 << " comparisons), linear answer " << al << " (" << cl << " comparisons)\n";
    }
    return s;
}
// printMeasures: prints the four measures of one policy. input: policy letter, m. output: none.
void printMeasures(char name, long long m[]) {
    cout << "Policy " << name << ": FULL " << m[0] << ", ZERO " << m[1] << ", MIN% " << m[2]
         << ", AVG% " << m[3] << "\n";
}
// part2: shares V by Policies A, B, C and searches. input: id, show. output: returns the P2 signature.
long long part2(long long id, bool show) {
    int p[13], type[MAXN], size[MAXN], lr[MAXN], lc[MAXN], order[MAXN], ids[MAXN];
    char code[MAXN][7];
    long long dem[MAXN], a[MAXN], b[MAXN], c[MAXN], mA[4], mB[4], mC[4], s = 0;
    makeParams(id, p);
    int n = p[PN];
    makePeople(id, n, type, size, code, lr, lc, dem);
    long long v = sumArray(dem, n) * p[PPCT] / 100;
    sortOrder(order, n, type, dem, p[PVAR]);
    policyA(order, n, dem, v, a);
    for (int i = 0; i < n; i++) ids[i] = i;
    policyB(ids, n, dem, v, b);
    policyC(n, type, dem, v, c);
    measures(a, dem, n, mA);
    measures(b, dem, n, mB);
    measures(c, dem, n, mC);
    sigAdd(s, v);
    for (int i = 0; i < n; i++) sigAdd(s, a[i]);
    for (int i = 0; i < n; i++) sigAdd(s, b[i]);
    for (int k = 0; k < 4; k++) sigAdd(s, mA[k]);
    for (int k = 0; k < 4; k++) sigAdd(s, mB[k]);
    if (show) {
        cout << "\n========== PART 2: SHARING THE WATER FAIRLY ==========\nV = " << v << "\nPolicy A order:";
        for (int k = 0; k < n; k++) cout << " " << order[k] + 1;
        cout << "\n" << setw(4) << "No" << setw(8) << "Code" << setw(10) << "Demand" << setw(10) << "A"
             << setw(10) << "B" << setw(10) << "C" << "\n";
        for (int i = 0; i < n; i++)
            cout << setw(4) << i + 1 << setw(8) << code[i] << setw(10) << dem[i] << setw(10) << a[i]
                 << setw(10) << b[i] << setw(10) << c[i] << "\n";
        printMeasures('A', mA);
        printMeasures('B', mB);
        printMeasures('C', mC);
    }
    s = searchPart(dem, n, v, show, s);
    if (show) cout << "P2 SIGNATURE = " << s << "\n";
    return s;
}

//__________ Part 3: The Emergency Tanker __________
// makeRequests: draws the tanker requests. input: id, m. output: litres s and priority p of each request.
void makeRequests(long long id, int m, int s[], int p[]) {
    long long st;
    startPart(st, id, 3);
    for (int j = 0; j < m; j++) { s[j] = rnd(st, 10, 90) * 100; p[j] = rnd(st, 1, 9); }
}
// tankerSearch: recursive TAKE / SKIP search over requests j to m-1 (Versions 1, 2, 3).
// input: requests, q, version, litres and priority so far, restP. output: best group, bestP, bestL, calls.
void tankerSearch(int j, int m, int s[], int p[], int q, int ver, int curL, int curP, int restP[],
                  bool take[], bool best[], int &bestP, int &bestL, long long &calls) {
    calls++;
    if (ver == 3 && curP + restP[j] < bestP) return;
    if (j == m) {
        if (curL <= q && (curP > bestP || (curP == bestP && curL < bestL))) {
            bestP = curP;
            bestL = curL;
            for (int k = 0; k < m; k++) best[k] = take[k];
        }
        return;
    }
    if (ver == 1 || curL + s[j] <= q) {
        take[j] = true;
        tankerSearch(j + 1, m, s, p, q, ver, curL + s[j], curP + p[j], restP, take, best, bestP, bestL, calls);
        take[j] = false;
    }
    tankerSearch(j + 1, m, s, p, q, ver, curL, curP, restP, take, best, bestP, bestL, calls);
}
// runTanker: starts one version of the search. input: m, s, p, q, ver. output: best, bestP, bestL, calls.
void runTanker(int m, int s[], int p[], int q, int ver, bool best[], int &bestP, int &bestL, long long &calls) {
    int restP[MAXM + 1];
    bool take[MAXM];
    restP[m] = 0;
    for (int j = m - 1; j >= 0; j--) restP[j] = restP[j + 1] + p[j];
    for (int j = 0; j < m; j++) take[j] = best[j] = false;
    bestP = bestL = 0;
    calls = 0;
    tankerSearch(0, m, s, p, q, ver, 0, 0, restP, take, best, bestP, bestL, calls);
}
// printGroup: prints the request numbers of a group. input: best, m. output: none.
void printGroup(bool best[], int m) {
    bool any = false;
    for (int j = 0; j < m; j++)
        if (best[j]) { cout << " " << j + 1; any = true; }
    if (!any) cout << " (empty)";
}
// addGroup: adds the request numbers of a group to a signature. input: s, best, m. output: new signature.
long long addGroup(long long s, bool best[], int m) {
    for (int j = 0; j < m; j++)
        if (best[j]) sigAdd(s, j + 1);
    return s;
}
// part3: runs the three versions and the small test. input: id, show. output: returns the P3 signature.
long long part3(long long id, bool show) {
    int p[13], s[MAXM], pr[MAXM], bp[4], bl[4];
    bool best[4][MAXM], same = true;
    long long calls[4], sig = 0;
    makeParams(id, p);
    int m = p[PM], q = p[PQ];
    makeRequests(id, m, s, pr);
    for (int v = 1; v <= 3; v++) runTanker(m, s, pr, q, v, best[v], bp[v], bl[v], calls[v]);
    for (int v = 2; v <= 3; v++)
        for (int j = 0; j < m; j++)
            if (best[v][j] != best[1][j]) same = false;
    int q4 = (s[0] + s[1] + s[2] + s[3]) / 2;
    runTanker(4, s, pr, q4, 2, best[0], bp[0], bl[0], calls[0]);
    for (int j = 0; j < m; j++) { sigAdd(sig, s[j]); sigAdd(sig, pr[j]); }
    sig = addGroup(sig, best[1], m);
    sigAdd(sig, bp[1]); sigAdd(sig, bl[1]);
    for (int v = 1; v <= 3; v++) sigAdd(sig, calls[v]);
    sigAdd(sig, q4);
    sig = addGroup(sig, best[0], 4);
    sigAdd(sig, bp[0]); sigAdd(sig, bl[0]); sigAdd(sig, calls[0]);
    if (!show) return sig;
    cout << "\n========== PART 3: THE EMERGENCY TANKER ==========\n";
    cout << "Capacity Q = " << q << " litres, " << m << " requests\n";
    for (int j = 0; j < m; j++)
        cout << "Request " << setw(2) << j + 1 << ": " << setw(5) << s[j] << " litres, priority " << pr[j] << "\n";
    cout << "Best group:";
    printGroup(best[1], m);
    cout << " (" << bl[1] << " litres, priority " << bp[1] << ")\n";
    for (int v = 1; v <= 3; v++) cout << "Version " << v << " calls = " << calls[v] << "\n";
    cout << "SAME ANSWER IN ALL VERSIONS: " << (same ? "YES" : "NO") << "\n";
    cout << "Small test: Q4 = " << q4 << ", best group:";
    printGroup(best[0], 4);
    cout << " (" << bl[0] << " litres, priority " << bp[0] << "), " << calls[0] << " calls\n";
    cout << "P3 SIGNATURE = " << sig << "\n";
    return sig;
}

//__________ Part 4: Map the Valley __________
// smoothOnce: each cell becomes the average of itself and its neighbours. input and output: h, R, C.
void smoothOnce(int h[][MC], int R, int C) {
    int t[MR][MC];
    for (int i = 0; i < R; i++)
        for (int j = 0; j < C; j++) {
            int sum = h[i][j], cnt = 1;
            for (int d = 0; d < 4; d++) {
                int ni = i + DR[d], nj = j + DC[d];
                if (ni >= 0 && ni < R && nj >= 0 && nj < C) { sum += h[ni][nj]; cnt++; }
            }
            t[i][j] = sum / cnt;
        }
    for (int i = 0; i < R; i++)
        for (int j = 0; j < C; j++) h[i][j] = t[i][j];
}
// placeCells: puts count wells (mark 1) or rocks (mark 2) on empty cells. input: state, R, C, count, mark. output: kind.
void placeCells(long long &st, int kind[][MC], int R, int C, int count, int mark) {
    for (int k = 0; k < count; k++) {
        int r, c;
        do { r = rnd(st, 0, R - 1); c = rnd(st, 0, C - 1); } while (kind[r][c] != 0);
        kind[r][c] = mark;
    }
}
// buildMap: builds heights, wells, rocks and rain in the PDF order. input: id, p. output: h, kind, rain.
void buildMap(long long id, int p[], int h[][MC], int kind[][MC], int rain[][MC]) {
    long long st;
    int R = p[PR], C = p[PC];
    startPart(st, id, 4);
    for (int i = 0; i < R; i++)
        for (int j = 0; j < C; j++) { h[i][j] = rnd(st, 0, 499); kind[i][j] = 0; }
    for (int k = 0; k < p[PSM]; k++) smoothOnce(h, R, C);
    int vr = rnd(st, 0, R - 1), vc = rnd(st, 0, C - 1);
    for (int i = 0; i < R; i++)
        for (int j = 0; j < C; j++) h[i][j] += 12 * (myAbs(i - vr) + myAbs(j - vc));
    placeCells(st, kind, R, C, p[PKW], 1);
    placeCells(st, kind, R, C, p[PKB], 2);
    int sr = rnd(st, 0, R - 1), sc = rnd(st, 0, C - 1), P = rnd(st, 60, 120);
    for (int i = 0; i < R; i++)
        for (int j = 0; j < C; j++) {
            rain[i][j] = P - 6 * (myAbs(i - sr) + myAbs(j - sc));
            if (rain[i][j] < 0 || kind[i][j] == 2) rain[i][j] = 0;
        }
}
// isSink: finds where water goes from (r, c). input: cell, map, dir.
// output: true if the cell is a sink, else the lowest neighbour in (nr, nc).
bool isSink(int r, int c, int h[][MC], int kind[][MC], int R, int C, int dir, int &nr, int &nc) {
    nr = r;
    nc = c;
    if (kind[r][c] == 1) return true;
    bool found = false;
    int bestH = 0;
    for (int k = 0; k < 4; k++) {
        int d = ORD[dir][k], ni = r + DR[d], nj = c + DC[d];
        if (ni < 0 || ni >= R || nj < 0 || nj >= C || kind[ni][nj] == 2) continue;
        if (!found || h[ni][nj] < bestH) { found = true; bestH = h[ni][nj]; nr = ni; nc = nj; }
    }
    if (found && bestH < h[r][c]) return false;
    nr = r;
    nc = c;
    return true;
}
// findSinkMemo: recursive findSink with memory. input: cell, map, dir, mr, mc. output: sink (sr, sc), calls.
void findSinkMemo(int r, int c, int h[][MC], int kind[][MC], int R, int C, int dir,
                  int mr[][MC], int mc[][MC], long long &calls, int &sr, int &sc) {
    calls++;
    if (mr[r][c] != -1) { sr = mr[r][c]; sc = mc[r][c]; return; }
    int nr, nc;
    if (isSink(r, c, h, kind, R, C, dir, nr, nc)) { sr = r; sc = c; } else
        findSinkMemo(nr, nc, h, kind, R, C, dir, mr, mc, calls, sr, sc);
    mr[r][c] = sr;
    mc[r][c] = sc;
}
// findSinkPlain: recursive findSink without memory. input: cell, map, dir. output: sink (sr, sc), calls counted.
void findSinkPlain(int r, int c, int h[][MC], int kind[][MC], int R, int C, int dir,
                   long long &calls, int &sr, int &sc) {
    calls++;
    int nr, nc;
    if (isSink(r, c, h, kind, R, C, dir, nr, nc)) { sr = r; sc = c; return; }
    findSinkPlain(nr, nc, h, kind, R, C, dir, calls, sr, sc);
}
// collectSinks: lists all sinks sorted by height (row, column order for ties). input: map, dir. output: sR, sC, returns count.
int collectSinks(int h[][MC], int kind[][MC], int R, int C, int dir, int sR[], int sC[]) {
    int nb = 0, nr, nc;
    for (int i = 0; i < R; i++)
        for (int j = 0; j < C; j++)
            if (kind[i][j] != 2 && isSink(i, j, h, kind, R, C, dir, nr, nc)) { sR[nb] = i; sC[nb] = j; nb++; }
    for (int i = 1; i < nb; i++) {
        int kr = sR[i], kc = sC[i], j = i - 1;
        while (j >= 0 && h[sR[j]][sC[j]] > h[kr][kc]) { sR[j + 1] = sR[j]; sC[j + 1] = sC[j]; j--; }
        sR[j + 1] = kr;
        sC[j + 1] = kc;
    }
    return nb;
}
// analyzeMap: calls both findSink versions for every non-rock cell and gives each cell its basin.
// input: map, dir. output: bas, sinks, nb, calls with memory cm and without cn.
void analyzeMap(int h[][MC], int kind[][MC], int R, int C, int dir, int bas[][MC],
                int sR[], int sC[], int &nb, long long &cm, long long &cn) {
    int mr[MR][MC], mc[MR][MC];
    for (int i = 0; i < R; i++)
        for (int j = 0; j < C; j++) mr[i][j] = mc[i][j] = -1;
    nb = collectSinks(h, kind, R, C, dir, sR, sC);
    cm = cn = 0;
    for (int i = 0; i < R; i++)
        for (int j = 0; j < C; j++) {
            bas[i][j] = -1;
            if (kind[i][j] == 2) continue;
            int sr, sc, tr, tc;
            findSinkMemo(i, j, h, kind, R, C, dir, mr, mc, cm, sr, sc);
            findSinkPlain(i, j, h, kind, R, C, dir, cn, tr, tc);
            for (int k = 0; k < nb; k++)
                if (sR[k] == sr && sC[k] == sc) bas[i][j] = k;
        }
}
// basinName: letter of basin k. input: k. output: A, B, C, ...
char basinName(int k) {
    return k < 26 ? (char)('A' + k) : (k < 52 ? (char)('a' + k - 26) : '?');
}
// basinStats: cells and water (rain x 200 litres) of every basin. input: bas, rain, R, C, nb. output: cells, water.
void basinStats(int bas[][MC], int rain[][MC], int R, int C, int nb, int cells[], long long water[]) {
    for (int k = 0; k < nb; k++) { cells[k] = 0; water[k] = 0; }
    for (int i = 0; i < R; i++)
        for (int j = 0; j < C; j++)
            if (bas[i][j] >= 0) { cells[bas[i][j]]++; water[bas[i][j]] += (long long)rain[i][j] * 200; }
}
// printFlow: prints the flow map (^ > v < o W #). input: map, dir. output: none.
void printFlow(int h[][MC], int kind[][MC], int R, int C, int dir) {
    cout << "Flow map:\n";
    for (int i = 0; i < R; i++) {
        for (int j = 0; j < C; j++) {
            int nr, nc;
            char ch;
            if (kind[i][j] == 2) ch = '#';
            else if (kind[i][j] == 1) ch = 'W';
            else if (isSink(i, j, h, kind, R, C, dir, nr, nc)) ch = 'o';
            else if (nr < i) ch = '^';
            else if (nr > i) ch = 'v';
            else if (nc > j) ch = '>';
            else ch = '<';
            cout << ' ' << ch;
        }
        cout << "\n";
    }
}
// printBasins: prints the basin map and the basin table. input: map, bas, sinks, nb, cells, water. output: none.
void printBasins(int h[][MC], int kind[][MC], int bas[][MC], int R, int C, int sR[], int sC[],
                 int nb, int cells[], long long water[]) {
    cout << "Basin map:\n";
    for (int i = 0; i < R; i++) {
        for (int j = 0; j < C; j++) cout << ' ' << (bas[i][j] < 0 ? '#' : basinName(bas[i][j]));
        cout << "\n";
    }
    cout << "Basin  Sink(r,c)  Height  Kind     Cells   Water(L)\n";
    for (int k = 0; k < nb; k++)
        cout << setw(5) << basinName(k) << "  (" << setw(2) << sR[k] << "," << setw(3) << sC[k] << ")"
             << setw(8) << h[sR[k]][sC[k]] << "  " << (kind[sR[k]][sC[k]] == 1 ? "WELL   " : "NATURAL")
             << setw(7) << cells[k] << setw(11) << water[k] << "\n";
}
// makeValley: builds the map of the ID and finds its basins (used by Parts 4 and 6).
// input: id, p. output: h, kind, bas, sinks, nb, cells, water, cm, cn.
void makeValley(long long id, int p[], int h[][MC], int kind[][MC], int bas[][MC], int sR[], int sC[],
                int &nb, int cells[], long long water[], long long &cm, long long &cn) {
    int rain[MR][MC];
    buildMap(id, p, h, kind, rain);
    analyzeMap(h, kind, p[PR], p[PC], p[PDIR], bas, sR, sC, nb, cm, cn);
    basinStats(bas, rain, p[PR], p[PC], nb, cells, water);
}
// part4: builds, analyses and prints the map. input: id, show. output: returns the P4 signature.
long long part4(long long id, bool show) {
    int p[13], h[MR][MC], kind[MR][MC], bas[MR][MC], sR[MAXB], sC[MAXB], cells[MAXB], nb;
    long long water[MAXB], cm, cn, s = 0;
    makeParams(id, p);
    int R = p[PR], C = p[PC];
    makeValley(id, p, h, kind, bas, sR, sC, nb, cells, water, cm, cn);
    for (int i = 0; i < R; i++)
        for (int j = 0; j < C; j++) sigAdd(s, h[i][j]);
    for (int i = 0; i < R; i++)
        for (int j = 0; j < C; j++) sigAdd(s, bas[i][j] < 0 ? 35 : (int)basinName(bas[i][j]));
    for (int k = 0; k < nb; k++) { sigAdd(s, sR[k]); sigAdd(s, sC[k]); sigAdd(s, cells[k]); sigAdd(s, water[k]); }
    sigAdd(s, cm); sigAdd(s, cn);
    if (!show) return s;
    cout << "\n========== PART 4: MAP THE VALLEY ==========\nHeight map:\n";
    for (int i = 0; i < R; i++) {
        for (int j = 0; j < C; j++) cout << setw(5) << h[i][j];
        cout << "\n";
    }
    printFlow(h, kind, R, C, p[PDIR]);
    printBasins(h, kind, bas, R, C, sR, sC, nb, cells, water);
    cout << "Calls with memory = " << cm << ", without memory = " << cn << "\n";
    cout << "P4 SIGNATURE = " << s << "\n";
    return s;
}

//__________ Part 5: Connect the Reservoirs __________
// makePipes: draws the pipe network as a matrix. input: id, nr. output: A (1 = pipe, 0 = no pipe).
void makePipes(long long id, int nr, long long A[][MNR]) {
    long long st;
    startPart(st, id, 5);
    for (int u = 0; u < nr; u++)
        for (int v = 0; v < nr; v++) A[u][v] = 0;
    for (int u = 0; u < nr; u++)
        for (int v = u + 1; v < nr; v++)
            if (rnd(st, 1, 100) <= 40) A[u][v] = A[v][u] = 1;
    for (int v = 1; v < nr; v++) {
        bool has = false;
        for (int u = 0; u < v; u++)
            if (A[u][v] == 1) has = true;
        if (!has) A[v - 1][v] = A[v][v - 1] = 1;
    }
}
// pipeList: lists the pipes in order. input: A, n. output: ends pu and pv, returns the number of pipes.
int pipeList(long long A[][MNR], int n, int pu[], int pv[]) {
    int np = 0;
    for (int u = 0; u < n; u++)
        for (int v = u + 1; v < n; v++)
            if (A[u][v] == 1) { pu[np] = u; pv[np] = v; np++; }
    return np;
}
// matCopy: copies a matrix. input: X, n. output: Z.
void matCopy(long long X[][MNR], long long Z[][MNR], int n) {
    for (int i = 0; i < n; i++)
        for (int j = 0; j < n; j++) Z[i][j] = X[i][j];
}
// matMul: Z = X x Y (mod 1000003) and counts one multiplication. input: X, Y, n. output: Z, mults.
void matMul(long long X[][MNR], long long Y[][MNR], long long Z[][MNR], int n, long long &mults) {
    long long t[MNR][MNR];
    for (int i = 0; i < n; i++)
        for (int j = 0; j < n; j++) {
            t[i][j] = 0;
            for (int k = 0; k < n; k++) t[i][j] = (t[i][j] + X[i][k] * Y[k][j] % MODW) % MODW;
        }
    matCopy(t, Z, n);
    mults++;
}
// powerRec: Method 2, recursive power A^k by halving. input: A, k, n. output: out, mults.
void powerRec(long long A[][MNR], int k, int n, long long out[][MNR], long long &mults) {
    if (k == 1) { matCopy(A, out, n); return; }
    long long hlf[MNR][MNR];
    powerRec(A, k / 2, n, hlf, mults);
    matMul(hlf, hlf, out, n, mults);
    if (k % 2 == 1) matMul(out, A, out, n, mults);
}
// det: recursive determinant, expanding along the first row. input: m, size s. output: the determinant, calls.
long long det(long long m[][MNR], int s, long long &calls) {
    calls++;
    if (s == 1) return m[0][0];
    long long total = 0, sub[MNR][MNR];
    for (int col = 0; col < s; col++) {
        for (int i = 1; i < s; i++) {
            int cj = 0;
            for (int j = 0; j < s; j++)
                if (j != col) sub[i - 1][cj++] = m[i][j];
        }
        total += (col % 2 == 0 ? 1 : -1) * m[0][col] * det(sub, s - 1, calls);
    }
    return total;
}
// plansByDet: Method 1, det of L without its last row and column. input: A, n. output: plans, calls.
long long plansByDet(long long A[][MNR], int n, long long &calls) {
    long long L[MNR][MNR];
    for (int i = 0; i < n; i++) {
        long long deg = 0;
        for (int j = 0; j < n; j++) { deg += A[i][j]; L[i][j] = (A[i][j] == 1) ? -1 : 0; }
        L[i][i] = deg;
    }
    calls = 0;
    return det(L, n - 1, calls);
}
// visit: recursive visit of every reservoir reachable from u. input: u, adj, n. output: seen.
void visit(int u, bool adj[][MNR], int n, bool seen[]) {
    seen[u] = true;
    for (int v = 0; v < n; v++)
        if (adj[u][v] && !seen[v]) visit(v, adj, n, seen);
}
// groupConnected: checks if the chosen pipes join all reservoirs. input: chosen, k, pipes, n. output: true or false.
bool groupConnected(int chosen[], int k, int pu[], int pv[], int n) {
    bool adj[MNR][MNR], seen[MNR];
    for (int i = 0; i < n; i++) {
        seen[i] = false;
        for (int j = 0; j < n; j++) adj[i][j] = false;
    }
    for (int t = 0; t < k; t++) adj[pu[chosen[t]]][pv[chosen[t]]] = adj[pv[chosen[t]]][pu[chosen[t]]] = true;
    visit(0, adj, n, seen);
    for (int i = 0; i < n; i++)
        if (!seen[i]) return false;
    return true;
}
// chooseGroups: Method 2, recursively makes every group of need pipes and tests it.
// input: start, depth, need, pipes, n, chosen. output: groups checked, plans found.
void chooseGroups(int start, int depth, int need, int np, int pu[], int pv[], int n,
                  int chosen[], long long &groups, long long &plans) {
    if (depth == need) {
        groups++;
        if (groupConnected(chosen, need, pu, pv, n)) plans++;
        return;
    }
    for (int t = start; t <= np - (need - depth); t++) {
        chosen[depth] = t;
        chooseGroups(t + 1, depth + 1, need, np, pu, pv, n, chosen, groups, plans);
    }
}
// countPlans: counts the pipe plans by both methods and prints them if show.
// input: A, n, show. output: res = plans by det, det calls, groups checked, plans by groups.
void countPlans(long long A[][MNR], int n, bool show, long long res[]) {
    int pu[MAXP], pv[MAXP], chosen[MNR];
    int np = pipeList(A, n, pu, pv);
    res[0] = plansByDet(A, n, res[1]);
    res[2] = res[3] = 0;
    chooseGroups(0, 0, n - 1, np, pu, pv, n, chosen, res[2], res[3]);
    if (show) {
        cout << "Plans by determinant = " << res[0] << " (det calls " << res[1] << ")\n";
        cout << "Plans by trying every group = " << res[3] << " (groups checked " << res[2] << ")\n";
    }
}
// printMatrix: prints a matrix with a letter for each row. input: X, n. output: none.
void printMatrix(long long X[][MNR], int n) {
    for (int i = 0; i < n; i++) {
        cout << "  " << (char)('A' + i) << ":";
        for (int j = 0; j < n; j++) cout << setw(9) << X[i][j];
        cout << "\n";
    }
}
// part5: pipes, matrix powers and pipe plans. input: id, show. output: returns the P5 signature.
long long part5(long long id, bool show) {
    int p[13], pu[MAXP], pv[MAXP];
    long long A[MNR][MNR], A2[MNR][MNR], W[MNR][MNR], W2[MNR][MNR], res[4], m1 = 0, m2 = 0, junk = 0, s = 0;
    makeParams(id, p);
    int n = p[PNR], K = p[PK];
    makePipes(id, n, A);
    int np = pipeList(A, n, pu, pv);
    matCopy(A, W, n);
    for (int t = 1; t < K; t++) matMul(W, A, W, n, m1);
    powerRec(A, K, n, W2, m2);
    matMul(A, A, A2, n, junk);
    if (show) {
        cout << "\n========== PART 5: CONNECT THE RESERVOIRS ==========\n" << n << " reservoirs, " << np << " pipes:";
        for (int t = 0; t < np; t++) cout << " " << (char)('A' + pu[t]) << (char)('A' + pv[t]);
        cout << "\nMatrix A:\n";
        printMatrix(A, n);
        cout << "Pipes at each reservoir / diagonal of A^2:";
        for (int i = 0; i < n; i++) cout << " " << A2[i][i];
        cout << "\nW = A^" << K << " (mod 1000003):\n";
        printMatrix(W, n);
        cout << "Multiplications: Method 1 = " << m1 << ", Method 2 = " << m2 << "\n";
    }
    countPlans(A, n, show, res);
    sigAdd(s, n); sigAdd(s, np);
    for (int t = 0; t < np; t++) { sigAdd(s, pu[t]); sigAdd(s, pv[t]); }
    for (int i = 0; i < n; i++)
        for (int j = 0; j < n; j++) sigAdd(s, W[i][j]);
    sigAdd(s, m1); sigAdd(s, m2);
    for (int k = 0; k < 4; k++) sigAdd(s, res[k]);
    if (show) cout << "P5 SIGNATURE = " << s << "\n";
    return s;
}

//__________ Part 6: The Control Room Report __________
// appendChar: adds one character to the end of out. input: out, len, ch. output: out, returns the new length.
int appendChar(char out[], int len, char ch) {
    out[len] = ch;
    out[len + 1] = '\0';
    return len + 1;
}
// appendNumber: adds the digits of x to out. input: out, len, x. output: out, returns the new length.
int appendNumber(char out[], int len, long long x) {
    char tmp[20];
    int k = 0;
    do { tmp[k++] = (char)('0' + x % 10); x /= 10; } while (x > 0);
    while (k > 0) len = appendChar(out, len, tmp[--k]);
    return len;
}
// buildReport: KAREZ + 6-digit ID + ':' + rows joined by '/', each row run-length encoded.
// input: id, bmap, R, C. output: out, returns its length.
int buildReport(long long id, char bmap[][MC], int R, int C, char out[]) {
    const char head[6] = "KAREZ";
    int len = 0;
    for (int i = 0; i < 5; i++) len = appendChar(out, len, head[i]);
    for (long long div = 100000; div > 0; div /= 10) len = appendChar(out, len, (char)('0' + id / div % 10));
    len = appendChar(out, len, ':');
    for (int r = 0; r < R; r++) {
        if (r > 0) len = appendChar(out, len, '/');
        int j = 0;
        while (j < C) {
            int k = j;
            while (k < C && bmap[r][k] == bmap[r][j]) k++;
            if (k - j > 1) len = appendNumber(out, len, k - j);
            len = appendChar(out, len, bmap[r][j]);
            j = k;
        }
    }
    return len;
}
// decodeReport: decodes the report back into a map. input: rep, len, R, C. output: dec, returns false if the shape is wrong.
bool decodeReport(const char rep[], int len, char dec[][MC], int R, int C) {
    int pos = 0, r = 0, c = 0;
    bool ok = true;
    while (pos < len && rep[pos] != ':') pos++;
    pos++;
    while (pos <= len) {
        if (pos == len || rep[pos] == '/') {
            if (c != C) ok = false;
            r++;
            c = 0;
            pos++;
            continue;
        }
        int cnt = 0;
        while (rep[pos] >= '0' && rep[pos] <= '9') cnt = cnt * 10 + (rep[pos++] - '0');
        if (cnt == 0) cnt = 1;
        char ch = rep[pos++];
        for (int t = 0; t < cnt; t++, c++)
            if (r < R && c < C) dec[r][c] = ch;
            else ok = false;
    }
    return ok && r == R;
}
// reportPart: builds, prints and checks the SMS report. input: id, bmap, R, C, show. output: returns its signature part.
long long reportPart(long long id, char bmap[][MC], int R, int C, bool show) {
    char rep[REPMAX], dec[MR][MC];
    int len = buildReport(id, bmap, R, C, rep);
    long long sms = (len + 159) / 160, h = 0, s = 0;
    for (int i = 0; i < len; i++) h = (h * 131 + (int)rep[i]) % MODS;
    bool ok = decodeReport(rep, len, dec, R, C);
    for (int i = 0; ok && i < R; i++)
        for (int j = 0; j < C; j++)
            if (dec[i][j] != bmap[i][j]) ok = false;
    sigAdd(s, len); sigAdd(s, sms); sigAdd(s, h);
    if (show)
        cout << "SMS report: " << rep << "\nLength " << len << ", SMS needed " << sms << ", hash " << h
             << "\nROUND TRIP: " << (ok ? "OK" : "FAILED") << "\n";
    return s;
}
// basinSupply: each basin feeds its own mohallas (fully, or by Policy B if short).
// input: mohallas, bas, nb, water. output: basin mb, litres got, tot = delivered, cut off, water left.
void basinSupply(int n, int lr[], int lc[], long long dem[], int bas[][MC], int R, int C, int nb,
                 long long water[], int mb[], long long got[], long long tot[]) {
    tot[0] = tot[1] = tot[2] = 0;
    for (int i = 0; i < n; i++) {
        mb[i] = bas[lr[i] * R / 100][lc[i] * C / 100];
        got[i] = 0;
        if (mb[i] < 0) tot[1]++;
    }
    for (int k = 0; k < nb; k++) {
        int ids[MAXN], cnt = 0;
        long long need = 0;
        for (int i = 0; i < n; i++)
            if (mb[i] == k) { ids[cnt++] = i; need += dem[i]; }
        if (need <= water[k]) {
            for (int t = 0; t < cnt; t++) got[ids[t]] = dem[ids[t]];
            tot[2] += water[k] - need;
        } else
            policyB(ids, cnt, dem, water[k], got);
    }
    for (int i = 0; i < n; i++) tot[0] += got[i];
}
// printSupply: prints the supply table and the totals. input: mohallas, mb, got, tot. output: none.
void printSupply(int n, char code[][7], int mb[], long long dem[], long long got[], long long tot[]) {
    cout << setw(4) << "No" << setw(8) << "Code" << setw(7) << "Basin" << setw(10) << "Demand"
         << setw(10) << "Received" << setw(9) << "Percent" << "\n";
    for (int i = 0; i < n; i++) {
        cout << setw(4) << i + 1 << setw(8) << code[i] << setw(7) << (mb[i] < 0 ? '#' : basinName(mb[i]))
             << setw(10) << dem[i] << setw(10) << got[i] << setw(8) << got[i] * 100 / dem[i] << "%";
        if (mb[i] < 0) cout << "  CUT OFF";
        cout << "\n";
    }
    cout << "Litres delivered = " << tot[0] << "\nMohallas cut off = " << tot[1]
         << "\nWater left in all basins = " << tot[2] << "\n";
}
// part6: the SMS report and the water supply of every mohalla. input: id, show. output: returns the P6 signature.
long long part6(long long id, bool show) {
    int p[13], type[MAXN], size[MAXN], lr[MAXN], lc[MAXN], mb[MAXN];
    int h[MR][MC], kind[MR][MC], bas[MR][MC], sR[MAXB], sC[MAXB], cells[MAXB], nb;
    char code[MAXN][7], bmap[MR][MC];
    long long dem[MAXN], got[MAXN], water[MAXB], tot[3], cm, cn;
    makeParams(id, p);
    int n = p[PN], R = p[PR], C = p[PC];
    makePeople(id, n, type, size, code, lr, lc, dem);
    makeValley(id, p, h, kind, bas, sR, sC, nb, cells, water, cm, cn);
    for (int i = 0; i < R; i++)
        for (int j = 0; j < C; j++) bmap[i][j] = bas[i][j] < 0 ? '#' : basinName(bas[i][j]);
    if (show) cout << "\n========== PART 6: THE CONTROL ROOM REPORT ==========\n";
    long long s = reportPart(id, bmap, R, C, show);
    basinSupply(n, lr, lc, dem, bas, R, C, nb, water, mb, got, tot);
    for (int i = 0; i < n; i++) { sigAdd(s, mb[i] < 0 ? 35 : (int)basinName(mb[i])); sigAdd(s, got[i]); }
    sigAdd(s, tot[0]); sigAdd(s, tot[2]);
    if (show) { printSupply(n, code, mb, dem, got, tot); cout << "P6 SIGNATURE = " << s << "\n"; }
    return s;
}

//__________ Commands __________
// findCode: sorts the codes A to Z and finds key by binary search. input: code, n, key. output: mohalla index or -1, comps.
int findCode(char code[][7], int n, const char key[], int &comps) {
    int idx[MAXN], lo = 0, hi = n - 1;
    for (int i = 0; i < n; i++) idx[i] = i;
    for (int i = 1; i < n; i++) {
        int k = idx[i], j = i - 1;
        while (j >= 0 && textCompare(code[idx[j]], code[k]) > 0) { idx[j + 1] = idx[j]; j--; }
        idx[j + 1] = k;
    }
    comps = 0;
    while (lo <= hi) {
        int mid = (lo + hi) / 2;
        comps++;
        int c = textCompare(code[idx[mid]], key);
        if (c == 0) return idx[mid];
        if (c < 0) lo = mid + 1;
        else hi = mid - 1;
    }
    return -1;
}
// runAll: runs Parts 0 to 6 (printed if show) and prints all signatures. input: id, show. output: none.
void runAll(long long id, bool show) {
    long long sig[7], fin = 0;
    sig[0] = part0(id, show); sig[1] = part1(id, show); sig[2] = part2(id, show); sig[3] = part3(id, show);
    sig[4] = part4(id, show); sig[5] = part5(id, show); sig[6] = part6(id, show);
    if (show) cout << "\n========== ALL SIGNATURES ==========\n";
    for (int k = 0; k < 7; k++) { sigAdd(fin, sig[k]); cout << "P" << k << " SIGNATURE = " << sig[k] << "\n"; }
    cout << "FINAL SIGNATURE = " << fin << "\n";
}
// readNumber: reads word idx as a number and prints the error if it fails. input: words, count, idx. output: v, true if ok.
bool readNumber(char words[][101], int count, int idx, long long &v) {
    if (idx >= count) { cout << "ERROR: missing value\n"; return false; }
    if (!textToNumber(words[idx], v)) { cout << "ERROR: bad number\n"; return false; }
    return true;
}
// printHelp: lists the commands. input: none. output: none.
void printHelp() {
    cout << "Commands:\n  ID n            set your ID (0 to 999999) and print Part 0\n  PARAMS          print Part 0\n"
         << "  PEOPLE / SHARE / TANKER    print Part 1 / 2 / 3\n  MAP / PIPES / REPORT       print Part 4 / 5 / 6\n"
         << "  FIND code       find a mohalla by its code\n  TESTMAP r c     test Part 4 on the next r lines\n"
         << "  TESTPIPES n m   test Part 5 on the next m lines\n  ALL             print Parts 0 to 6 and all signatures\n"
         << "  SIGN            print only the signatures\n  HELP / QUIT     this list / stop the program\n";
}
// cmdId: ID n, sets the ID and prints Part 0. input: words, count. output: id.
void cmdId(char words[][101], int count, long long &id) {
    long long v;
    if (!readNumber(words, count, 1, v)) return;
    if (v > 999999) { cout << "ERROR: ID must be from 0 to 999999\n"; return; }
    id = v;
    part0(id, true);
}
// cmdFind: FIND code, finds a mohalla by its code. input: words, count, id. output: none (prints).
void cmdFind(char words[][101], int count, long long id) {
    if (count < 2) { cout << "ERROR: missing value\n"; return; }
    int p[13], type[MAXN], size[MAXN], lr[MAXN], lc[MAXN], comps;
    char code[MAXN][7], key[101];
    long long dem[MAXN];
    makeParams(id, p);
    makePeople(id, p[PN], type, size, code, lr, lc, dem);
    textCopy(key, words[1]);
    toCapital(key);
    int i = findCode(code, p[PN], key, comps);
    if (i < 0)
        cout << "Code " << key << " not found (" << comps << " comparisons)\n";
    else
        cout << "Found mohalla " << i + 1 << ": " << code[i] << ", type " << TYPECH[type[i]] << ", size "
             << size[i] << ", demand " << dem[i] << " (" << comps << " comparisons)\n";
}
// cmdTestMap: TESTMAP r c, reads r lines of heights and prints the Part 4 results. input: words, count, id. output: none.
void cmdTestMap(char words[][101], int count, long long id) {
    long long r, c, v;
    if (!readNumber(words, count, 1, r) || !readNumber(words, count, 2, c)) return;
    int p[13], h[MR][MC], kind[MR][MC], rain[MR][MC], bas[MR][MC], sR[MAXB], sC[MAXB], cells[MAXB], nb;
    long long water[MAXB], cm, cn;
    char line[101], w[MAXW][101];
    bool ok = true;
    makeParams(id, p);
    for (int i = 0; i < r; i++) {
        if (!cin.getline(line, 101)) line[0] = '\0';
        int k = splitWords(line, w);
        for (int j = 0; j < c; j++) {
            h[i][j] = kind[i][j] = rain[i][j] = 0;
            if (j < k && textToNumber(w[j], v)) h[i][j] = (int)v;
            else ok = false;
        }
    }
    if (!ok) { cout << "ERROR: missing value\n"; return; }
    analyzeMap(h, kind, (int)r, (int)c, p[PDIR], bas, sR, sC, nb, cm, cn);
    basinStats(bas, rain, (int)r, (int)c, nb, cells, water);
    printFlow(h, kind, (int)r, (int)c, p[PDIR]);
    printBasins(h, kind, bas, (int)r, (int)c, sR, sC, nb, cells, water);
    cout << "Calls with memory = " << cm << ", without memory = " << cn << "\n";
}
// cmdTestPipes: TESTPIPES n m, reads m pipes like A B and prints the plans. input: words, count. output: none.
void cmdTestPipes(char words[][101], int count) {
    long long n, m, res[4], A[MNR][MNR];
    if (!readNumber(words, count, 1, n) || !readNumber(words, count, 2, m)) return;
    char line[101], w[MAXW][101];
    bool ok = true;
    for (int i = 0; i < n; i++)
        for (int j = 0; j < n; j++) A[i][j] = 0;
    for (long long t = 0; t < m; t++) {
        if (!cin.getline(line, 101)) line[0] = '\0';
        if (splitWords(line, w) < 2) { ok = false; continue; }
        toCapital(w[0]);
        toCapital(w[1]);
        int u = w[0][0] - 'A', v = w[1][0] - 'A';
        if (u < 0 || u >= n || v < 0 || v >= n || u == v) ok = false;
        else A[u][v] = A[v][u] = 1;
    }
    if (!ok) cout << "ERROR: missing value\n";
    else countPlans(A, (int)n, true, res);
}
// handleLine: runs one command line with a switch. input: line, id. output: id may change, returns false for QUIT.
bool handleLine(char line[], long long &id) {
    char words[MAXW][101];
    int count = splitWords(line, words), cmd = -1;
    if (count == 0) return true;
    cout << ">> " << line << "\n";
    toCapital(words[0]);
    for (int k = 0; k < 15; k++)
        if (textCompare(words[0], CMDS[k]) == 0) cmd = k;
    if (cmd < 0) { cout << "ERROR: unknown command\n"; return true; }
    if (id < 0 && cmd != 0 && cmd != 13 && cmd != 14) { cout << "ERROR: give ID first\n"; return true; }
    switch (cmd) {
    case 0: cmdId(words, count, id); break;
    case 1: part0(id, true); break;
    case 2: part1(id, true); break;
    case 3: part2(id, true); break;
    case 4: part3(id, true); break;
    case 5: part4(id, true); break;
    case 6: part5(id, true); break;
    case 7: part6(id, true); break;
    case 8: cmdFind(words, count, id); break;
    case 9: cmdTestMap(words, count, id); break;
    case 10: cmdTestPipes(words, count); break;
    case 11: runAll(id, true); break;
    case 12: runAll(id, false); break;
    case 13: printHelp(); break;
    case 14: return false;
    }
    return true;
}

//__________ Main __________
// main: prints the first line and reads commands until QUIT or the end of the input.
int main() {
    char line[101];
    long long id = -1;
    cout << "KAREZ-26 by Mariam Asif, CMS ID 601024\n";
    while (cin.getline(line, 101))
        if (!handleLine(line, id)) break;
    return 0;
}

