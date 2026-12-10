```C++

struct ST {

    const int n, m;
    vector<vector<int>> f;
    vector<int> Log;

    ST (int n, vector<int> &a) : n(n), m(__lg(n) + 1) {
        f = vector(n + 1, vector<int> (m + 1, 0));
        Log = vector(n + 1, 0ll);

        for (int i = 1; i <= n; i ++ ) f[i][0] = a[i];
        for (int i = 2; i <= n; i ++ ) Log[i] = Log[i / 2] + 1;
        for (int j = 1; j <= m; j ++ ){
            for (int i = 1; i <= n; i ++ ){
                if (i + (1ll << j - 1ll) > n) break;
                f[i][j] = get(f[i][j - 1], f[i + (1 << j - 1)][j - 1]);
            }
        }
    }

    inline int get (int &x, int &y) {
        return gcd(x, y);
    }

    inline int query(int l, int r) {
        int len = Log[r - l + 1];
        return get(f[l][len], f[r - (1 << len) + 1][len]);
    }
};

```