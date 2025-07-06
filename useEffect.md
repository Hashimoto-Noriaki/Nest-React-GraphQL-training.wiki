```useAuth.ts

useEffect(() => {
    const token = localStorage.getItem('token');
    try {
        if (token) {
            const decodedToken = jwtDecode<Payload>(token);
            if (decodedToken.exp * 1000 < Date.now()) {
                // トークンの有効期限が切れている
                localStorage.removeItem('token');
                setAuthInfo({ checked: true, isAuthenticated: false });
            } else {
                // トークンが有効期限内
                setAuthInfo({ checked: true, isAuthenticated: true });
            }
        } else {
            // トークンが存在しない場合
            setAuthInfo({ checked: true, isAuthenticated: false });
        }
    } catch (error) {
        // トークンが壊れていたり不正だった場合
        setAuthInfo({ checked: true, isAuthenticated: false });
    }
}, []);
return authInfo;
```