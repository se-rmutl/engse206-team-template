# แม่แบบของทุกไฟล์

ห้ามแก้ไฟล์ในโฟลเดอร์นี้ ให้คัดลอกไปวางตามตำแหน่งในตาราง แล้วเขียนในไฟล์ที่คัดลอกไป

ทำไมไม่วางไฟล์ไว้ที่ปลายทางตั้งแต่แรก: ระบบตรวจการส่งดูเวลาจาก commit แรกที่ไฟล์เข้ามาในตำแหน่งนั้น ถ้าไฟล์อยู่ตั้งแต่วันสร้าง repo ทุกงานจะดูเหมือนส่งตั้งแต่วันแรก

| แม่แบบ | คัดลอกไปที่ | เริ่มครั้งที่ | อยู่ในคะแนน |
|---|---|---|---|
| `SRS-01-problem.md` | `srs/SRS-01-problem.md` | 2 | A1 |
| `SRS-02-requirements.md` | `srs/SRS-02-requirements.md` | 3 | A1 |
| `W03-ai-interview.md` | `srs/W03-ai-interview.md` | 3 | ไม่คิดคะแนน |
| `SRS-03-models.md` | `srs/SRS-03-models.md` | 4 | A1 |
| `SRS-04-change.md` | `srs/SRS-04-change.md` | 6–7 | ไม่อยู่ใน A1 (ใช้ต่อในเล่ม Design) |
| `DES-01-architecture.md` | `design/DES-01-architecture.md` | 7 | A2 |
| `DES-02-detailed.md` | `design/DES-02-detailed.md` | 8 | A2 |
| `DES-03-prototype.md` | `design/DES-03-prototype.md` | 9 | A2 |
| `DES-04-review.md` | `design/DES-04-review.md` | 8 | A2 |
| `DES-05-next-steps.md` | `design/DES-05-next-steps.md` | 11 | A2 |
| `A6-ID.md` | `individual/A6-รหัสนักศึกษา.md` | 4 (ในคาบ) | A6 รายคน |
| `A5-evidence-ID.md` | `individual/A5-evidence-รหัสนักศึกษา.md` | 10 (ท้ายคาบ) | ประกอบ A5 |
| `practice-ID.md` | `individual/practice-รหัสนักศึกษา.md` | 2 | ไม่คิดคะแนน |

วันครบกำหนดจริงดูที่[หน้าสิ่งที่ต้องส่งของเว็บรายวิชา](https://se-rmutl.github.io/engse206/deliverables.html)

## คัดลอกอย่างไร

บนเครื่อง (macOS หรือ Linux ใน Git Bash ก็ใช้ได้)

```
cp templates/SRS-01-problem.md srs/SRS-01-problem.md
git add srs/SRS-01-problem.md
git commit -m "SRS-01: เริ่ม Problem Brief"
git push
```

บนเว็บ GitHub: เปิดไฟล์แม่แบบ กดปุ่ม Raw คัดลอกทั้งหมด แล้วไปที่โฟลเดอร์ปลายทาง กด Add file › Create new file ตั้งชื่อตามตาราง วางแล้ว Commit
