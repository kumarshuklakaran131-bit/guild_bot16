# Admin Unlimited — Backend Note

Frontend (DRIFT/client.html) ab `role == "admin"` par:
- Credits badge: ∞ (Basic + Premium)
- Groups limit: unlimited (N / ∞)
- Launch confirm: "Unlimited (Admin)", $0.00
- Coupon create: credit check skip

Zip me `/api/auth/login`, `/api/me`, `/api/client/launch` ka server code nahi tha
(sirf frontend + bot engine tha). Real enforcement apne auth/credits server me
ye 3 jagah lagao:

1. `/api/me` response me `"role": "admin"` bhejo (admin user ke liye).
2. `/api/client/launch` (aur `/api/admin/group-action`):
       if user.role == "admin":
           # credits deduct MAT karo, max_groups check skip karo
           pass
       else:
           check_and_deduct_credits(...)
           check_max_groups(...)
3. Admin ke liye refund me credits add mat karo (unlimited hai, jarurat nahi).
