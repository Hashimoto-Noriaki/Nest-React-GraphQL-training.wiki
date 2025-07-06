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
### 超細かく分解する


<img width="924" alt="スクリーンショット 2025-07-06 15 11 39" src="https://github.com/user-attachments/assets/3792682a-37fe-40b3-9c7a-80d67d8858bf" />

<img width="415" alt="スクリーンショット 2025-07-06 15 12 05" src="https://github.com/user-attachments/assets/b3a57f89-1165-4d07-b04f-16558e720f88" />

<img width="935" alt="スクリーンショット 2025-07-06 15 12 19" src="https://github.com/user-attachments/assets/906ccd30-bbec-485b-8ff1-1886fd452170" />

<img width="948" alt="スクリーンショット 2025-07-06 15 12 30" src="https://github.com/user-attachments/assets/fe23592d-423e-4afd-85a3-f240dfe084f3" />

<img width="603" alt="スクリーンショット 2025-07-06 15 12 46" src="https://github.com/user-attachments/assets/83f5169e-c8ad-4472-a26d-5749c395bb92" />

<img width="1036" alt="スクリーンショット 2025-07-06 15 13 01" src="https://github.com/user-attachments/assets/c933d613-7c83-44cd-b186-5fd29efcb5ff" />

<img width="926" alt="スクリーンショット 2025-07-06 15 13 16" src="https://github.com/user-attachments/assets/2b90fdac-eaee-4747-a632-c591bc4b8e64" />

<img width="933" alt="スクリーンショット 2025-07-06 15 13 28" src="https://github.com/user-attachments/assets/b6699e92-cad3-4942-a172-1c10a536f25f" />

<img width="906" alt="スクリーンショット 2025-07-06 15 13 40" src="https://github.com/user-attachments/assets/8feeb720-2153-433b-ac54-607f4409fa65" />
















