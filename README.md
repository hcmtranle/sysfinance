# Sysfinance - Nhánh riêng
Luồng: GitHub => Vercel => https://sysfinance.trithuclab.net
Tách biệt hoàn toàn với finance.trithuclab.net

## Deploy lần đầu
1. Push repo này lên GitHub (branch main)
2. Vercel > Add New > Project > Import Git Repository > chọn repo này
3. Framework Preset: Other / Static
4. Deploy
5. Vercel > Settings > Domains > thêm sysfinance.trithuclab.net
6. DNS ở nhà cung cấp domain: CNAME sysfinance -> cname.vercel-dns.com.

## Sửa sau này
Sửa code > git push > Vercel tự deploy lại, không cần up tay.
