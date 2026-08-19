# Wazuh XDR – Nhóm 15

## 📌 Giới thiệu

Đây là đồ án môn **An toàn mạng máy tính nâng cao**, thực hiện bởi **Nhóm 15 – NT534.Q21.ANTT**.

Đề tài tập trung vào việc **tìm hiểu, triển khai và thực nghiệm Wazuh XDR** – một nền tảng bảo mật mã nguồn mở hỗ trợ giám sát, phát hiện và phản hồi các mối đe dọa trên nhiều lớp hạ tầng.

Trong đồ án, nhóm xây dựng một môi trường lab mô phỏng hệ thống **SOC**, kết hợp giữa endpoint, network và cloud để kiểm chứng khả năng phát hiện và phản hồi của Wazuh.

## 🛠️ Nội dung chính

Đồ án triển khai và thực nghiệm các tính năng:

* **File Integrity Monitoring (FIM)**
* **Log Analysis**
* **Cloud Security Monitoring** với AWS CloudTrail
* **Malware Detection & YARA Integration**
* **LLM Enrichment**
* **Active Response**
* **Vulnerability Detection**
* Tích hợp log từ **pfSense / Suricata**
* Phân tích và phát hiện các kịch bản tấn công trên **Host, Network và Cloud**

Các thành phần chính trong môi trường lab gồm **Wazuh Manager, Wazuh Indexer, Wazuh Dashboard, Wazuh Agent, pfSense, Kali Linux, Windows Endpoint và DVWA Server**.

## 🔐 Một số kịch bản thực nghiệm

Nhóm thực hiện nhiều kịch bản tấn công và phòng thủ như:

* File modification / deletion
* Path Traversal
* Brute Force
* AWS IAM User & S3 Bucket manipulation
* Malware Mirai detection bằng YARA
* Tự động xóa malware bằng Active Response
* Phát hiện CVE trên Google Chrome

Các kịch bản được thực hiện trên nhiều lớp khác nhau nhằm minh họa khả năng **Extended Detection and Response (XDR)** của Wazuh.

## 🎯 Mục tiêu

* Tìm hiểu kiến trúc và cơ chế hoạt động của Wazuh XDR.
* Xây dựng môi trường lab mô phỏng SOC.
* Thực hành giám sát và phân tích security logs.
* Kiểm chứng khả năng phát hiện các cuộc tấn công.
* Tìm hiểu cơ chế tự động phản hồi sự cố.
* Tích hợp các công cụ như **YARA, Suricata và LLM** vào hệ thống.

## 👥 Thành viên

* **Nguyễn Huỳnh Nhân** – 23521080
* **Võ Hoài Nam** – 23520990

**Lớp:** NT534.Q21.ANTT
**Môn học:** An toàn mạng máy tính nâng cao
**Năm học:** 2025–2026

## 📄 Báo cáo

Báo cáo đầy đủ trình bày kiến trúc hệ thống, mô hình triển khai, cấu hình, các kịch bản thực nghiệm, kết quả đạt được và hướng phát triển của đề tài.

---

> **Project:** Wazuh XDR
> **Course:** Advanced Computer Network Security
> **Team:** 15 – NT534.Q21.ANTT
