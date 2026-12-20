---
title: "Triển khai ứng dụng"
date: 2026-12-19
weight: 5
chapter: false
pre: "<b>5.5. </b>"
---

## Tổng quan

GamePulse sử dụng kiến trúc triển khai container dựa trên Docker và Docker Compose.

Các service của ứng dụng được đóng gói thành container image và phân phối thông qua GitHub Container Registry (GHCR). Amazon EC2 đóng vai trò là môi trường lưu trữ ứng dụng, trong khi Amazon RDS cung cấp cơ sở dữ liệu PostgreSQL được quản lý.

Caddy Gateway đóng vai trò là điểm tiếp nhận các yêu cầu từ người dùng và định tuyến lưu lượng API đến các backend service tương ứng.

Kiến trúc này giúp tách biệt quá trình triển khai ứng dụng với hạ tầng cơ sở dữ liệu, đồng thời đơn giản hóa việc cập nhật hệ thống.

## Mục tiêu

- Chuẩn bị cấu hình môi trường production.
- Cấu hình kết nối ứng dụng đến Amazon RDS.
- Bảo vệ các biến môi trường chứa thông tin nhạy cảm.
- Triển khai container bằng Docker Compose.
- Kiểm tra trạng thái container và khả năng hoạt động của ứng dụng.

## Nội dung

- [5.5.1. Chuẩn bị cấu hình production](5.5.1-prepare-production-configuration/)
- [5.5.2. Triển khai và kiểm tra container](5.5.2-deploy-and-verify-containers/)