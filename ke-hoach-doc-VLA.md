# Kế hoạch đọc bài báo VLA

**Bài báo:** Kawaharazuka et al., *Vision-Language-Action Models for Robotics: A Review Towards Real-World Applications*, IEEE Access, 2025
**Số người đọc:** 2 (A và B)
**Hạn trình bày với thầy:** Thứ 6, 11/12/2026

---

## Cách chia việc

Hình 1 của bài đã chia sẵn thành hai khối: **mô hình** (Mục III–V) và **dữ liệu + triển khai trên robot thật** (Mục VI–VII). Kế hoạch chia việc theo hai khối này, có điều chỉnh để khối lượng mỗi người khoảng 11–12 trang.

## Phần chung (cả hai cùng đọc)

- **Đọc trước:** Abstract, I (Introduction), II (Challenges)
- Xem kỹ **Hình 1, 2, 3**, vì đây là "bản đồ" của cả bài.
- **Đọc cuối:** VIII (Recommendations), IX (Future directions), X (Conclusion)

---

## Người A – Mô hình VLA được xây dựng thế nào

Đọc theo thứ tự:

1. **III – Design strategy & transition**: lịch sử các thế hệ mô hình (CLIPort → RT-1/RT-2/RT-X → OpenVLA → Octo → RDT-1B → π0 → LAPA → π0.5, GR00T N1). Đọc trước để nắm tên các mô hình.
2. **IV-A + Hình 4 – Sensorimotor models**: 7 kiểu kiến trúc. Đây là phần cốt lõi của bài.
3. **IV-D3 – Action**: cách biểu diễn hành động, gồm token rời rạc (binning, FAST), giải mã liên tục bằng MLP, diffusion/flow matching, latent action và cross-embodiment. Phần này giải thích vì sao có 7 kiểu kiến trúc ở trên.
4. **IV-B – World model** (Hình 5) và **IV-C – Affordance-based model** (Hình 6).
5. **IV-E – Emerging techniques**: kiến trúc phân cấp (hierarchical) và Chain-of-Thought.
6. **V-A, V-B, V-D – Training**: học có giám sát, học tự giám sát, pre-training/post-training, VLM backbone, gradient insulation, freeze backbone hay fine-tune toàn bộ, LoRA.

**Kiến thức cần ôn trước:** Transformer/ViT, CLIP/SigLIP, ý tưởng cơ bản của diffusion và flow matching.

---

## Người B – Dữ liệu và đưa VLA lên robot thật

Đọc theo thứ tự:

1. **VI-A – Data collection**: teleoperation (ALOHA, GELLO, AnyTeleop, Open-TeleVision, Bunny-VisionPro), thiết bị proxy (UMI, DexUMI, DexCap), thu thập dữ liệu người và pipeline gán nhãn.
2. **VI-B + Bảng 1 – Datasets**: các bộ dữ liệu người (Ego4D…), mô phỏng (MimicGen…) và robot thật (OXE, DROID, AgiBot World).
3. **VI-C – Data augmentation**: tăng cường dữ liệu cho ảnh, ngôn ngữ và hành động.
4. **IV-D1, D2, D4 – Modalities**: bộ mã hóa ảnh và ngôn ngữ; các modality bổ sung (âm thanh, xúc giác, 3D).
5. **VII + Bảng 2 – Real-world**: loại robot, benchmark đánh giá (LIBERO, CALVIN, ManiSkill, SIMPLER, RoboArena), ứng dụng thực tế.
6. **V-C, V-E**: dùng RL để fine-tune VLA và tăng tốc khi chạy thật (RTC, VLA-Cache).

**Gợi ý:** người nghiên cứu teleoperation nên nhận phần B, vì Mục VI-A1 nói trực tiếp về teleoperation và có thể liên hệ với đề tài của mình.

---

## Cần ghi lại khi đọc

Với mỗi nhóm mô hình hoặc phương pháp, ghi lại:

| Mục | Nội dung |
|---|---|
| Đầu vào | ảnh, ngôn ngữ, proprioception, … |
| Backbone | Transformer / VLM nào |
| Action head / đầu ra | rời rạc, diffusion hay flow matching |
| Ưu / nhược điểm | |
| Mô hình đại diện | 1–2 mô hình |

Chỉ cần nắm các mô hình đại diện, không cần đi hết tài liệu tham khảo.

---

## Lịch trình

| Thời gian | Việc |
|---|---|
| T3–T4 (1–2/12) | Cả hai đọc phần chung. Tối T4 họp 30 phút để thống nhất thuật ngữ. |
| T5–CN (3–6/12) | Mỗi người đọc phần riêng theo thứ tự ở trên. |
| T2 (7/12) | Giảng chéo: mỗi người giảng phần mình cho người kia trong khoảng 40 phút. |
| T3–T4 (8–9/12) | Mỗi người làm slide phần mình rồi ghép lại. |
| T5 (10/12) | Tập trình bày và chuẩn bị câu hỏi phản biện. |
| **T6 (11/12)** | **Trình bày với thầy.** |

## Thứ tự trình bày

1. **A:** mở đầu (I, II)
2. **A:** phần mô hình (III, IV-A/B/C/D3/E, V-A/B/D)
3. **B:** phần dữ liệu và triển khai (VI, IV-D1/2/4, VII, V-C/E)
4. **B:** kết luận (VIII, IX) và liên hệ với hướng teleoperation
