# The Witcher 3 Mod Tool — Yomi

Tài liệu và công cụ tham khảo cho The Witcher 3 trong hệ sinh thái [Yomi-Game Mod Launcher](https://github.com/YomiHub-Project/Yomi-Game-Mode).

## Nội dung / Contents

- [Giới thiệu / About](#giới-thiệu--about)
- [Bắt đầu / Getting started](#bắt-đầu--getting-started)
- [Sử dụng / Usage](#sử-dụng--usage)
- [Tác giả / Authors](#tác-giả--authors)
- [Giấy phép / License](#giấy-phép--license)

## Giới thiệu / About

Extension Yomi 0.0.9 dự kiến quản lý mod thư mục và mở [Witcher Script Merger](https://github.com/AnotherSymbiote/WitcherScriptMerger) để hỗ trợ xử lý xung đột script. Không giả định extension đã phát hành.

The planned 0.0.9 Yomi extension manages folder mods and opens Witcher Script Merger for script conflicts; availability depends on the release.

## Bắt đầu / Getting started

Cần bản game tương thích. Sao lưu dữ liệu và kiểm tra yêu cầu của từng mod trước khi thay đổi tệp. Tải Script Merger từ tác giả và theo hướng dẫn upstream.

Use a compatible game version, back up your data and review each mod's requirements. Download Script Merger from its author and follow its instructions.

## Sử dụng / Usage

Theo kế hoạch, thư mục `modXXX` đặt trong `<game>\mods\`, còn `dlcXXX` trong `<game>\dlc\`; mod bị tắt được chuyển sang `<game>\mods_disabled\`. Script Merger có thể hỗ trợ xử lý xung đột nhưng không bảo đảm mọi mod tương thích.

The planned layout places `modXXX` folders under `<game>\mods\` and `dlcXXX` under `<game>\dlc\`; disabled mods move to `<game>\mods_disabled\`. Script Merger can help resolve conflicts but cannot guarantee compatibility.

## Tác giả / Authors

- [YomiHub-Project](https://github.com/YomiHub-Project) — repository và tích hợp Yomi.
- [AnotherSymbiote và các cộng tác viên](https://github.com/AnotherSymbiote/WitcherScriptMerger) — Witcher Script Merger (MIT).
- [MelekTaus](https://gamebanana.com/mods/34502) — W3HC (Witcher 3 Hunter's Config).
- [ModKitchen](https://www.nexusmods.com/witcher3/mods/389) — công cụ ModKit trong `pass_kitchen_modkitchen.zip`; tên tác giả chưa được xác minh từ tệp đi kèm.
- PrMinisterG — trích xuất các DLL AMD, theo `amd-1040-104-1-0-40/README.txt`.

Các công cụ cũ có thể không tương thích với bản game hiện hành; xem tài liệu và giấy phép riêng của tác giả trước khi sử dụng.

## Giấy phép / License

Xem [LICENSE](LICENSE) của repository và điều khoản riêng của từng công cụ. The Witcher là nhãn hiệu của chủ sở hữu tương ứng; dự án này không liên kết với CD PROJEKT.
