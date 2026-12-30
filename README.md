# Placement ZTCG Internship

## Project Purpose
Yahan 2-3 lines mein likho ke ye repo Placement.pk Cloud Security
& DevSecOps internship ke liye hai aur is ka maqsad secret-safe
DevSecOps work ki foundation banana hai.

## Security Practices
- Yahan likho ke .gitignore secret files ko upload honay se rokta hai.
- Yahan likho ke Gitleaks repo mein secrets scan karta hai.
- Yahan likho ke real passwords ya API keys kabhi commit nahi karne.

## Running the Secret Scanner
Yahan scanner ki command likho:
gitleaks detect --source . -v

## Secrets Policy
Yahan likho ke secrets environment variables ya secrets manager
mein rakhne hain, code ya GitHub repo mein nahi.
