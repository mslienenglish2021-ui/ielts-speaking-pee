# ielts-speaking-pee

Claude skill dạy, xây câu trả lời mẫu và chấm **IELTS Speaking** theo mô hình **PEE/A** (Point – Explain – Example/Alternative).

- **Part 1** là nền móng: trả lời thẳng (P), giải thích (E), thêm ví dụ hoặc góc khác (E/A). Mỗi câu trả lời 2–4 câu, khoảng 15–25 giây.
- **Part 2**: mỗi bullet trên cue card là một vòng PEE/A, đào sâu phần Explain, phần bối cảnh kể như một câu chuyện.
- **Part 3**: chính là Part 1 được khái quát hoá và học thuật hoá, thêm phản biện để kéo dài câu trả lời.

## Cấu trúc
```
ielts-speaking-pee/
├── SKILL.md                      # Mô hình, thư viện cụm từ, công thức theo dạng câu hỏi, ánh xạ band, quy trình chấm
└── references/
    └── research-notes.md         # Tổng hợp 22 nguồn (British Council, IDP, Oxford ELT, IELTS Liz, ...)
```

## Cài đặt
Tải thư mục `ielts-speaking-pee/` thành file .zip rồi tải lên Claude (Settings → Capabilities → Skills), hoặc chép vào `~/.claude/skills/` khi dùng Claude Code.

## Lưu ý
Phần ánh xạ band trong SKILL.md là diễn giải từ IELTS Speaking Band Descriptors bản công khai. Đối chiếu bản chính thức trên ielts.org khi cần trích nguyên văn. Band ước lượng chỉ dùng để luyện tập.
