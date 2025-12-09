#include <bits/stdc++.h>
using namespace std;
using ll = long long;
int main(){
    ios::sync_with_stdio(false);
    cin.tie(nullptr);
    int t;
    if(!(cin>>t)) return 0;
    while(t--){
        int n,m;
        cin>>n>>m;
        vector<ll>w(m);
        for(int i=0;i<m;i++){
            int u,v; ll wi;
            cin>>u>>v>>wi;
            w[i]=wi;
        }
        if(m==n-1){
            cout<<-1<<"\n";
            continue;
        }
        sort(w.begin(), w.end());
        ll sum=0;
        for(int i=0;i<n-1;i++) sum+=w[i];
        cout<<sum<<"\n";
    }
    return 0;
}
