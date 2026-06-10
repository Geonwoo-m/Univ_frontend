## 🔧 결제 도메인 작업 내역 (feature/payment)
 
### 1. `frontend/package.json` — proxy 설정 추가
 
```json
"proxy": "http://localhost:8080"
```
 
- React(3000포트) → 백엔드(8080포트) API 요청 시 **CORS 에러 방지**
- `/api/...` 요청을 자동으로 백엔드로 프록시 처리
- 개발환경 전용 설정 (빌드 후 배포 시 별도 처리 필요)
---
 
### 2. `frontend/public/index.html` — 토스페이먼츠 SDK 로드
 
```html
<title>N빵 - 유한대학교 공동구매</title>
<script src="https://js.tosspayments.com/v1/payment"></script>
```
 
- 결제창 호출을 위해 토스페이먼츠 JS SDK를 **전역으로 로드**
- 앱 타이틀을 `N빵 - 유한대학교 공동구매`로 변경
---
 
### 3. `frontend/src/App.js` — 결제 페이지 Route 등록
 
```javascript
import PaymentPage from './pages/payment/PaymentPage';
import PaymentSuccessPage from './pages/payment/PaymentSuccessPage';
import PaymentFailPage from './pages/payment/PaymentFailPage';
 
<Route path="/payment" element={<PaymentPage />} />
<Route path="/payment/success" element={<PaymentSuccessPage />} />
<Route path="/payment/fail" element={<PaymentFailPage />} />
```
 
| 경로 | 컴포넌트 | 역할 |
|------|----------|------|
| `/payment` | `PaymentPage` | 결제 진행 화면 |
| `/payment/success` | `PaymentSuccessPage` | 결제 성공 후 리다이렉트 |
| `/payment/fail` | `PaymentFailPage` | 결제 실패 후 리다이렉트 |
 
> 토스페이먼츠 결제창 승인/실패 후 콜백 URL로 위 경로를 사용합니다.
 
---
 
### 4. `frontend/src/pages/home/HomePage_v2.jsx` — 카드 클릭 시 결제 이동
 
```javascript
import { useNavigate } from 'react-router-dom';
 
const navigate = useNavigate();
 
const handleProductClick = (product) => {
  navigate('/payment', { state: { product } });
};
 
// 카드에 onClick 연결
<div onClick={() => handleProductClick(item)} ...>
```
 
- 상품 카드 클릭 시 `/payment` 페이지로 이동
- `state: { product }` 로 상품 데이터를 함께 전달
- `PaymentPage`에서 `useLocation()`으로 수신하여 토스 결제창에 활용
---
