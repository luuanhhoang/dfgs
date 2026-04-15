# THỐNG KÊ TOÀN BỘ DỰ ÁN HUNR_Server78
# Hồi Ức Ngọc Rồng Online - Game Server

> **Nền tảng**: Spring Boot + MySQL + Custom Binary Protocol
> **Ngôn ngữ**: Java (472 file, 33+ package)
> **Database**: hunr_2025 (MySQL 8)
> **Game Port**: 14445 | **API Port**: 1707

---

## MỤC LỤC

1. [Hệ thống Tài khoản & Nhân vật](#1-hệ-thống-tài-khoản--nhân-vật)
2. [Hệ thống Chiến đấu](#2-hệ-thống-chiến-đấu)
3. [Hệ thống Skill (Kỹ năng)](#3-hệ-thống-skill-kỹ-năng)
4. [Hệ thống Item & Trang bị](#4-hệ-thống-item--trang-bị)
5. [Hệ thống Chế tạo & Nâng cấp](#5-hệ-thống-chế-tạo--nâng-cấp-combine)
6. [Hệ thống Boss](#6-hệ-thống-boss-50-boss)
7. [Hệ thống Mob](#7-hệ-thống-mob-85-loại)
8. [Hệ thống Map & Khu vực](#8-hệ-thống-map--khu-vực-100-map)
9. [Hệ thống Phó bản (Instance)](#9-hệ-thống-phó-bản-instancetzone)
10. [Hệ thống Nhiệm vụ](#10-hệ-thống-nhiệm-vụ-questtask)
11. [Hệ thống Bang hội (Clan)](#11-hệ-thống-bang-hội-clan)
12. [Hệ thống Giao dịch & Kinh tế](#12-hệ-thống-giao-dịch--kinh-tế)
13. [Hệ thống Vòng quay may mắn](#13-hệ-thống-vòng-quay-may-mắn-gachalucky)
14. [Hệ thống Ngọc Rồng](#14-hệ-thống-ngọc-rồng-dragon-ball)
15. [Hệ thống Đệ tử & Pet](#15-hệ-thống-đệ-tử--pet)
16. [Hệ thống Sự kiện](#16-hệ-thống-sự-kiện-event)
17. [Hệ thống Bảng xếp hạng](#17-hệ-thống-bảng-xếp-hạng-leaderboard---15-bảng)
18. [Hệ thống Xã hội](#18-hệ-thống-xã-hội)
19. [Hệ thống Sưu tập & Thành tựu](#19-hệ-thống-sưu-tập--thành-tựu)
20. [Hệ thống Đặc biệt](#20-hệ-thống-đặc-biệt)
21. [Hệ thống Admin & Bảo mật](#21-hệ-thống-admin--bảo-mật)
22. [Database](#22-database-hunr_2025-mysql)
23. [Cấu hình Server](#23-cấu-hình-server)
24. [Kiến trúc dự án](#24-kiến-trúc-dự-án)

---

## 1. HỆ THỐNG TÀI KHOẢN & NHÂN VẬT

### 1.1 Quản lý tài khoản
- Đăng ký tài khoản mới
- Đăng nhập (3 phương thức xác thực)
- Khóa / Mở khóa tài khoản
- Xác minh Email / Số điện thoại

### 1.2 Quản lý nhân vật
- Tạo nhân vật mới (tối đa 3 slot)
- Xóa nhân vật
- Chọn nhân vật để chơi

### 1.3 Hệ thống Class
- **3 chủng tộc chính**: Trái Đất, Namek, Xayda
- Mỗi class có skill tree riêng
- Hệ thống NClass template

### 1.4 Tùy chỉnh nhân vật
- Giới tính (Nam / Nữ)
- Kiểu đầu (head / head2)
- Kiểu thân (body)
- Kiểu chân (leg)
- Chọn tàu vũ trụ (ship)

### 1.5 Hệ thống phát triển
- **Level & EXP** (nhân 5x)
- **Tiền tệ**: Vàng (Gold), Ngọc (Gem), Ngọc khóa (Gem Lock), Thỏi vàng (Gold Bar)
- **Tiềm năng** (Potential points) - phân bổ chỉ số
- **Luyện tập võ thuật** (type_trainning)

### 1.6 Chỉ số nhân vật
| Chỉ số | Mô tả |
|--------|--------|
| HP | Máu |
| MP | Năng lượng |
| Attack | Sức đánh |
| Defense | Phòng thủ |
| Agility | Nhanh nhẹn |
| Critical | Tỷ lệ chí mạng |
| Dodge | Tỷ lệ né |
| Potential | Điểm tiềm năng |

**File chính**: `com.ngocrong.user.Player.java`, `com.ngocrong.user.User.java`, `com.ngocrong.user.Info.java`

---

## 2. HỆ THỐNG CHIẾN ĐẤU

### 2.1 Loại chiến đấu
- **PvE**: Player vs NPC/Mob (PLAYER_ATTACK_NPC)
- **PvP**: Player vs Player (PLAYER_ATTACK_PLAYER, PLAYER_VS_PLAYER)
- **Boss**: Đánh boss đơn / tổ đội
- **Party**: Chiến đấu nhóm (CLAN_PARTY)

### 2.2 Hệ thống sát thương
- Sát thương thường (basic attack)
- Sát thương skill
- Nguyên tố: Lửa / Băng / Gió
- Hồi máu (healing)
- Buff / Debuff

### 2.3 Hệ thống PK
- Loại PK (UPDATE_PK, UPDATE_TYPE_PK)
- Danh sách kẻ thù (ENEMY_LIST)
- Thông báo tấn công

### 2.4 Chết & Hồi sinh
- Xử lý khi chết (ME_DIE, PLAYER_DIE, NPC_DIE)
- Mất EXP khi chết (ME_DIE_EXP_DOWN)
- Rơi item khi chết
- Các lựa chọn hồi sinh

### 2.5 Tính năng khác
- **Autoplay** - Tự động chiến đấu (AUTOPLAY command)
- **Captcha chống bot** (MOB_CAPCHA)

**File chính**: `com.ngocrong.user.Player.java`, `com.ngocrong.effect.*`

---

## 3. HỆ THỐNG SKILL (KỸ NĂNG)

### 3.1 Framework
- **50+ skill** được định nghĩa
- Mỗi class có skill riêng
- Tối đa **6+ skill** trang bị đồng thời
- Hệ thống cooldown

### 3.2 Loại skill
| Loại | Ví dụ |
|------|-------|
| Tấn công năng lượng | Kamehameha, Masenko, Galick Gun |
| Hỗ trợ | Hồi máu, Buff |
| Quỷ thuật | Skill Namek |
| Biến hình | Super Saiyan, Đại Namek |
| Đặc biệt | SpecialSkill - class riêng |

### 3.3 Thao tác skill
- Học skill qua sách (USE_BOOK_SKILL)
- Nâng cấp skill
- Trang bị / Gỡ skill
- Focus / Defocus toggle
- Xem thông tin skill
- Skill Option - thuộc tính tùy chỉnh

### 3.4 Skill Pet
- Pet có skill riêng (SkillPet.java)
- Skill đệ tử (nr_skill_disciple)

**File chính**: `com.ngocrong.skill.*` (Skill.java, SkillTemplate.java, SpecialSkill.java, SkillPet.java)

---

## 4. HỆ THỐNG ITEM & TRANG BỊ

### 4.1 Tổng quan
- **1000+ item** định nghĩa trong ItemName.java
- Item có ID duy nhất
- Mỗi item tối đa **6 option** (thuộc tính phụ)
- Hệ thống chất lượng item (Thường, Tinh luyện, Nâng cao...)

### 4.2 Slot trang bị (6 slot)
| Slot | Tên | Ví dụ |
|------|-----|-------|
| 1 | Vũ khí | Kiếm, Gậy, Găng |
| 2 | Áo | Áo vải, Áo da, Áo sắt, Áo long xẩy |
| 3 | Quần | Quần vải, Quần da, Quần bạc, Quần vàng |
| 4 | Gang tay | Gang vải, Gang sắt, Gang bạc |
| 5 | Giày | Giày vải, Giày da, Giày sắt |
| 6 | Trang sức | Bộ trang sức các loại |

### 4.3 Bộ trang bị theo dòng
- Bộ Kame
- Bộ Kakarot
- Bộ Vegeta
- Bộ Dragon Scale (Long xẩy dạ)
- Bộ Regional (vùng miền)
- Và nhiều bộ khác...

### 4.4 Kho đồ
| Loại | Mô tả |
|------|--------|
| Túi đồ (Bag) | Inventory chính, mở rộng được (numberCellBag) |
| Rương (Box) | Kho phụ, mở rộng được (numberCellBox) |
| Rương Ngọc Rồng | boxCrackBall - chứa ngọc rồng |
| Cây ma thuật | magicTree storage |
| Quick slot | 12+ phím tắt item |

### 4.5 Thao tác item
- Trang bị / Tháo trang bị
- Chia nhỏ item (ITEM_SPLIT)
- Sắp xếp túi / rương
- Vứt đồ / Nhặt đồ (solo hoặc party)
- Item có thời hạn (ItemTime - tạm thời / sự kiện)

**File chính**: `com.ngocrong.item.*` (Item.java, ItemTemplate.java, ItemName.java)

---

## 5. HỆ THỐNG CHẾ TẠO & NÂNG CẤP (Combine)

### 5.1 Nâng cấp trang bị
| Chức năng | File | Mô tả |
|-----------|------|--------|
| Nâng cấp cơ bản | NangCap.java | Nâng sao trang bị (1-16 sao) |
| Nâng cấp nâng cao | NangCap_2.java | Nâng cấp cấp 2 |
| Nâng Chân Thiên Tử | NangCapChanThienTu.java | Nâng cấp item thần |

### 5.2 Tỷ lệ nâng cấp sao
| Sao | Tỷ lệ | Chi phí |
|-----|--------|---------|
| 1 sao | 80% | 100M |
| 2 sao | 55% | 200M |
| 3 sao | 30% | 400M |
| 5 sao | 10% | 1B |
| 10 sao | 1% | 10B |
| 16 sao | 0.005% | 700B |

### 5.3 Hệ thống đá & ngọc
| Chức năng | File | Mô tả |
|-----------|------|--------|
| Nhập đá | NhapDa.java | Gắn đá vào trang bị |
| Nhập ngọc | NhapNgoc.java | Gắn ngọc vào trang bị |
| Ghép đá nâng cấp | GhepDaNangCap.java | Kết hợp đá |

### 5.4 Hệ thống Porata
| Chức năng | File | Mô tả |
|-----------|------|--------|
| Nâng Porata | NangPorata.java | Nâng cấp Porata |
| Nâng Porata 3 | NangPorata3.java | Nâng cấp Porata cấp 3 |
| Nâng Option Porata | NangOptionPorata.java | Nâng option Porata |
| Nâng Option Porata 3 | NangOptionPorata3.java | Nâng option Porata 3 |

### 5.5 Kích hoạt & Tách
| Chức năng | File | Mô tả |
|-----------|------|--------|
| Ghép kích hoạt | GhepKichHoat.java | Kích hoạt trang bị |
| Tách đồ kích hoạt | TachDoKichHoat.java | Tách/giải kích hoạt |
| Đổi đồ kích hoạt | DoiDoKichHoat.java | Chuyển đổi kích hoạt |
| Đổi đồ hủy diệt | DoiDoHuyDiet.java | Chuyển đổi hủy diệt |

### 5.6 Pha lê & Chuyển hóa
| Chức năng | File | Mô tả |
|-----------|------|--------|
| Ép Pha Lê | EpPhaLe.java | Ép pha lê vào item |
| Pha Lê Hóa | PhaLeHoa.java | Pha lê hóa item |
| Chuyển Hóa | ChuyenHoa.java | Chuyển hóa item |
| Ma Thuật Hóa | MaThuatHoa.java | Ma thuật hóa item |

### 5.7 Hệ thống Linh Thú
| Chức năng | File | Mô tả |
|-----------|------|--------|
| Áp Linh Thú | ApLinhThu.java | Gắn linh thú vào item |
| Nâng cấp Linh Thú | NangCapLinhThu.java | Nâng cấp linh thú |
| Nâng bậc Linh Thú | NangBacLinhThu.java | Nâng bậc linh thú |
| Nâng chỉ số Linh Thú | NangChiSoLinhThu.java | Nâng stat linh thú |
| Xóa chỉ số Linh Thú | XoaChiSoLinhThu.java | Reset stat linh thú |

### 5.8 Khác
| Chức năng | File | Mô tả |
|-----------|------|--------|
| Capsule VIP Pro | CapsuleVipPro.java | Capsule VIP |
| Capsule VIP Pro Option | CapsuleVipProOption.java | Option capsule VIP |
| Nâng Item Đệ Tử | NangItemDeTu.java | Nâng item đệ tử |
| Nâng Nhẫn Ánh Sáng | NangNhanAnhSang.java | Nâng nhẫn ánh sáng |

**File chính**: `com.ngocrong.combine.*` (Combine.java, CombineFactory.java, CombineType.java)

---

## 6. HỆ THỐNG BOSS (50+ BOSS)

### 6.1 Đại Hội Võ Thuật (ĐHVT/DHVT23)
| Boss | File |
|------|------|
| Bardock | Bardock.java |
| Chần Xu | ChanXu.java |
| Chà Pa | ChaPa.java |
| Jacky Chun | JackyChun.java |
| Lưu Lưu | LiuLiu.java |
| Ô Đo | ODo.java |
| Picolo | Picolo.java |
| Pon Put | PonPut.java |
| Sói Héc Quyn | SoiHecQuyn.java |
| Tàu Pay Pay | TauPayPay.java |
| Thiên Xin Hàng | ThienXinHang.java |
| Xinbato | Xinbato.java |
| Yamcha | Yamcha.java |

### 6.2 Fide (Frieza Force)
| Boss | File |
|------|------|
| Fide | Fide.java |
| Fide Gold | FideGold.java |
| Cooler | Cooler.java |
| KuKu | KuKu.java |
| RamBo | RamBo.java |
| Số 1-4 | So1.java - So4.java |
| Tiểu Đội Trưởng | TieuDoiTruong.java |
| Map Đầu Đinh | MapDauDinh.java |

### 6.3 Android Saga
| Boss | File |
|------|------|
| Android 13, 14, 15 | Android13.java, Android14.java, Android15.java |
| Android 19, 20 | Android19.java, Android20.java |
| Dark Pic | DarkPic.java |
| Pic, Poc | Pic.java, Poc.java |
| King Kong | KingKong.java |

### 6.4 Mabu (Majin) Arc
| Boss | File |
|------|------|
| Mabu | Mabu.java |
| Bùi Bùi | BuiBui.java |
| Drabura | Drabura.java |
| Yacon | Yacon.java |

### 6.5 Cell Saga
| Boss | File |
|------|------|
| Siêu Bọ Hung | SieuBoHung.java |
| Xên Bọ Hung | XenBoHung.java |
| Xên Con | XenCon.java |

### 6.6 Karin Tower
| Boss | File |
|------|------|
| Karin | Karin.java |
| Tào Pai Pai | TaoPaiPai.java |
| Yajiro | Yajiro.java |

### 6.7 Tây Du (Ngũ Hành Sơn)
| Boss | File |
|------|------|
| Ngộ Không | NgoKhong.java |
| Bát Giới | BatGioi.java |
| Đường Tăng | DuongTang.java |

### 6.8 Team Bojack
| Boss | File |
|------|------|
| Bojack | Bojack.java |
| Super Bojack | SuperBojack.java |
| Bido | Bido.java |
| Bujin | Bujin.java |
| Kogu | Kogu.java |
| Zangya | Zangya.java |

### 6.9 Hải Tặc (One Piece Crossover)
| Boss | File |
|------|------|
| Luffy | Luffy.java |
| Zoro | Zoro.java |
| Nami | Nami.java |
| Usopp | Usopp.java |
| Sanji | Sanji.java |
| Chopper | Chopper.java |
| Robin | Robin.java |
| Franky | Franky.java |
| Brook | Brook.java |

### 6.10 Tương Lai Saga
| Boss | File |
|------|------|
| Zamasu | Zamasu.java |
| Zamasu Fusion | ZamasuFusion.java |
| Black Goku | BlackGoku.java |
| Black White | BlackWhite.java |

### 6.11 Bills Arc
| Boss | File |
|------|------|
| Berus (Bills) | Berus.java |
| Whis | Whis.java |

### 6.12 Boss khác
- GaPika, Shizuka, Raiti, Chilled, MaTroi, MatTroi
- BaoCat, ThoDaiCa, DuongTang, ThoiKhong
- GinyuForce, GeneralBlue, GeneralWhite
- BossSurvival, BossTet1, BossTet2
- Broly, SuperBroly, SuperMabu
- Hirudegarn, Cumber

**File chính**: `com.ngocrong.bot.boss.*`, `com.ngocrong.bot.BossManager.java` (9 manager files)

---

## 7. HỆ THỐNG MOB (85+ LOẠI)

### 7.1 Phân loại Mob
| Nhóm | Ví dụ |
|------|-------|
| Động vật | Khủng long, Gà, Heo, Ếch |
| Quái vật | Quỷ, Ma, Xác sống |
| Ngoài hành tinh | Alien, Robot |
| Quân đội | Red Ribbon Army soldiers |
| Chiến binh | Saiyan warriors |
| Ma thuật | Magical beings |

### 7.2 Thông tin Mob
- 85 loại mob trong MobName.java
- Mỗi mob có: HP, MP, tấn công, phòng thủ, tốc độ
- Hệ thống spawn theo tọa độ (MobCoordinate)
- Loot table riêng cho mỗi mob
- MobFactory - tạo mob động
- MobType - phân loại mob

### 7.3 Mob đặc biệt
- BigBoss.java - Boss cỡ lớn
- NewBoss.java - Boss mới
- GuardRobot.java - Robot bảo vệ
- Octopus.java - Bạch tuộc

**File chính**: `com.ngocrong.mob.*` (Mob.java, MobTemplate.java, MobFactory.java, MobName.java)

---

## 8. HỆ THỐNG MAP & KHU VỰC (100+ MAP)

### 8.1 Khu vực đầu game
| Map | Mô tả |
|-----|--------|
| Làng Aru | Làng khởi đầu |
| Đồi Hoa Cúc | Khu vực tập luyện đầu |
| Thung Lũng Tre | Khu rừng tre |

### 8.2 Khu vực giữa game
| Map | Mô tả |
|-----|--------|
| Rừng Nấm | Rừng nấm |
| Rừng Xương | Rừng xương |
| Đảo Kame | Đảo của Quy Lão |
| Động Karin | Hang Karin |
| Làng Mori | Làng Mori |

### 8.3 Khu vực cao cấp
| Map | Mô tả |
|-----|--------|
| Núi Guru | Núi Guru (Namek) |
| Làng Kakarot | Làng Kakarot |
| Rừng Bamboo | Rừng tre |
| Nam Kame | Phía nam Kame |
| Thành Phố Vegeta | TP Vegeta |
| Trạm Tàu Vũ Trụ | Spaceship station |

### 8.4 Khu vực đấu trường
| Map | Mô tả |
|-----|--------|
| Arena | Đấu trường PvP |
| Đại Hội Võ Thuật | Tournament |
| Tường Thành 1-3 | Thành lũy |

### 8.5 Khu vực Boss
| Map | Mô tả |
|-----|--------|
| Tháp Karin | Tháp Karin |
| Trại Linh Fide | Căn cứ Frieza |
| Vực Chết | Khu vực nguy hiểm |
| Hành Tinh Kaio | Hành tinh thần |
| Phòng Tập Thời Gian | Gravity training |

### 8.6 Khu vực đặc biệt
| Map | Mô tả |
|-----|--------|
| Pirate Port | Cảng hải tặc |
| Pirate Cave | Hang hải tặc |
| Ngũ Hành Sơn | Núi Ngũ Hành |
| Black Dragon Ball | Map ngọc rồng đen |
| BaseBabidi | Căn cứ Babidi |
| Barrack | Doanh trại |

**File chính**: `com.ngocrong.map.*` (MapManager.java, MapService.java, MapName.java)

---

## 9. HỆ THỐNG PHÓ BẢN (Instance/TZone)

### 9.1 Danh sách phó bản
| Phó bản | File | Mô tả |
|---------|------|--------|
| Arena | Arena.java | Đấu trường PvP |
| Arena 23 | Arena23.java | Đấu trường cấp 23+ |
| Arena Siêu Hạng | ArenaSieuHang.java | Đấu trường hạng cao |
| Clan Territory | ClanTerritory.java | Lãnh thổ bang hội |
| Gravity Room | GravityRoom.java | Phòng trọng lực |
| Spaceship Room | SpaceshipRoom.java | Phòng tàu vũ trụ |
| Treasure Cave | TreasureCave.java | Hang kho báu |
| Octopus Cave | OctopusCave.java | Hang bạch tuộc |
| Karin Forest | KarinForest.java | Rừng Karin |
| Karin Tower | KarinTower.java | Tháp Karin |
| Southeast Karin | SoutheastKarin.java | Đông Nam Karin |
| Command Room | CommandRoom.java | Phòng chỉ huy |
| Pirate Port | PiratePort.java | Cảng hải tặc |
| Pirate Cave | PirateCave.java | Hang hải tặc |
| Ngũ Hành Sơn | NguHanhSon.java | Núi Ngũ Hành |
| Martial Arts Festival | MartialArtsFestival.java | Đại hội võ thuật |
| Martial Congress | MartialCongress.java | Hội nghị võ thuật |
| Cliff | Cliff.java | Vách đá |
| BaseBabidi | BaseBabidi.java | Căn cứ Babidi |
| Barrack / ZBarrack | Barrack.java | Doanh trại |
| Treasure / ZTreasure | Treasure.java | Kho báu |
| MapSingle | MapSingle.java | Phó bản đơn |
| Home | Home.java | Nhà |
| Waiting Area | WaitingArea.java | Phòng chờ |
| Boss Tết | Boss_Tet.java | Map boss Tết |

**File chính**: `com.ngocrong.map.tzone.*`

---

## 10. HỆ THỐNG NHIỆM VỤ (Quest/Task)

### 10.1 Cấu trúc
- **Task.java** - Instance nhiệm vụ (tiến độ)
- **TaskTemplate.java** - Định nghĩa nhiệm vụ
- **TaskText.java** - Hội thoại & mô tả nhiệm vụ

### 10.2 Loại nhiệm vụ
| Loại | Mô tả |
|------|--------|
| Nhiệm vụ chính tuyến | Main story quests |
| Nhiệm vụ hàng ngày | Daily quests |
| Nhiệm vụ lặp lại | Repeatable quests |
| Nhiệm vụ sự kiện | Event quests |

### 10.3 Thao tác
- Nhận nhiệm vụ (GET_TASK_ORDER)
- Cập nhật tiến độ (GET_TASK_UPDATE)
- Hoàn thành & nhận thưởng
- Theo dõi nhiệm vụ hiện tại

### 10.4 Hệ thống Bái Sư
- **BaiSu.java** - Hệ thống sư phụ / đệ tử
- Nhận nhiệm vụ từ sư phụ
- Phần thưởng bái sư

**File chính**: `com.ngocrong.task.*`, `com.ngocrong.user.func.BaiSu.java`

---

## 11. HỆ THỐNG BANG HỘI (Clan)

### 11.1 Quản lý bang
| Chức năng | Command | Mô tả |
|-----------|---------|--------|
| Tạo bang | CREATE_CLAN | Tạo bang hội mới |
| Giải tán bang | - | Xóa bang hội |
| Mời thành viên | CLAN_INVITE | Gửi lời mời |
| Tham gia / Rời bang | - | Join / Leave |

### 11.2 Thông tin bang
- Tên bang & Viết tắt
- Logo bang (40+ mẫu - ClanImageName)
- Slogan bang
- Cấp bang & Điểm bang
- Giới hạn thành viên (max_member)
- Rương bang (item_box)

### 11.3 Vai trò
| Vai trò | Quyền hạn |
|---------|-----------|
| Bang chủ (Leader) | Toàn quyền |
| Thành viên (Member) | Quyền cơ bản |

### 11.4 Tính năng bang
- **Lãnh thổ bang** (Clan Territory) - phó bản riêng
- **Tin nhắn bang** (ClanMessage)
- **Quyên góp** (donate) & **Nhận quyên góp** (receive_donate)
- **Phần thưởng bang** (ClanReward)
- **Điểm bang** (clan_point, current_point)
- **Sức mạnh bang** (power_point)

**File chính**: `com.ngocrong.clan.*` (Clan.java, ClanManager.java, ClanMember.java)

---

## 12. HỆ THỐNG GIAO DỊCH & KINH TẾ

### 12.1 Cửa hàng NPC (Shop)
- Mua item từ NPC (ITEM_BUY)
- Bán item cho NPC (ITEM_SALE)
- Shop chia theo tab danh mục (Tab.java)
- Giá cả theo cấu hình

### 12.2 Ký gửi (Consignment)
| Chức năng | Mô tả |
|-----------|--------|
| Đăng bán | Đặt item lên sàn giao dịch |
| Mua | Mua item từ người chơi khác |
| Trạng thái | Theo dõi item (ConsignmentItemStatus) |
| Lịch sử | Ghi nhận giao dịch |

### 12.3 Giao dịch trực tiếp
| Command | Mô tả |
|---------|--------|
| TRADE_INVITE | Mời giao dịch |
| TRADE_LOCK_ITEM | Khóa item giao dịch |
| TRADE_ACCEPT | Chấp nhận giao dịch |
| TRADE_INVITE_CANCEL | Hủy giao dịch |

### 12.4 Hệ thống tiền tệ
| Loại | Mô tả |
|------|--------|
| Vàng (Gold/Coin) | Tiền tệ chính |
| Ngọc (Gem/Diamond) | Tiền tệ premium |
| Ngọc khóa (Gem Lock) | Ngọc không giao dịch được |
| Thỏi vàng (Gold Bar) | Tiền nạp cao cấp |

**File chính**: `com.ngocrong.shop.*` (Shop.java, Consignment.java, ConsignmentItem.java)

---

## 13. HỆ THỐNG VÒNG QUAY MAY MẮN (Gacha/Lucky)

### 13.1 Các loại vòng quay
| Loại | File | Chi phí |
|------|------|---------|
| Vòng quay Vàng | GoldLucky.java | Gold |
| Vòng quay Ngọc | GemLucky.java | Gem |
| Vòng quay Ngọc khóa | GemLockLucky.java | Gem Lock |
| Vòng quay Thỏi vàng | GoldBarLucky.java | Gold Bar |
| Vòng quay Tết | VongQuayTet.java | Sự kiện |

### 13.2 Tính năng
- Hiệu ứng quay (LUCKY_ROUND command)
- Phần thưởng ngẫu nhiên
- Đảm bảo phần thưởng đặc biệt
- Lịch sử quay

**File chính**: `com.ngocrong.lucky.*`

---

## 14. HỆ THỐNG NGỌC RỒNG (Dragon Ball)

### 14.1 Gọi Rồng
| Loại | File | Mô tả |
|------|------|--------|
| Gọi Rồng thường | CallDragon.java | Triệu hồi thần long |
| Gọi Rồng 1 Sao | CallDragon1Star.java | Rồng 1 sao |
| Gọi Rồng Namek | CallDragonNamek.java | Rồng Namek (cooldown ngắn) |

### 14.2 Crack Ball (Đập Ngọc Rồng)
- CrackBall.java - Cơ chế đập ngọc
- Reward.java - Phần thưởng
- boxCrackBall - Rương chứa ngọc
- QUAYSO command - Quay số

### 14.3 Black Dragon Ball
- MBlackDragonBall.java - Map ngọc rồng đen
- ZBlackDragonBall.java - Zone ngọc rồng đen

**File chính**: `com.ngocrong.calldragon.*`, `com.ngocrong.crackball.*`

---

## 15. HỆ THỐNG ĐỆ TỬ & PET

### 15.1 Đệ tử (Disciple)
| Loại | File | Mô tả |
|------|------|--------|
| Đệ tử chính | Disciple.java | Companion chiến đấu |
| Mini Đệ tử | MiniDisciple.java | Đệ tử nhỏ |
| Bot ảo | VirtualBot.java | AI bot đi theo |
| Bot Song Sinh | VirtualBot_SoSinh.java | Bot cặp |
| Hộ tống | Escort.java | NPC hộ tống |
| Trọng tài | TrongTai.java | NPC hỗ trợ |

### 15.2 Pet
- **PetFollow.java** - Pet đi theo nhân vật
- **PET_STATUS** - Trạng thái pet
- Pet có skill riêng (SkillPet)
- Cưỡi pet

### 15.3 Trứng Mabu
- **MabuEgg.java** - Hệ thống ấp trứng
- Thời gian ấp (last_time_create, time_done)
- Nở thành pet Mabu

### 15.4 Nâng cấp đệ tử
- Nâng Item Đệ Tử (NangItemDeTu)
- Skill đệ tử riêng (nr_skill_disciple)
- Chỉ số đệ tử

**File chính**: `com.ngocrong.bot.Disciple.java`, `com.ngocrong.bot.PetFollow.java`

---

## 16. HỆ THỐNG SỰ KIỆN (Event)

### 16.1 Sự kiện lớn
| Sự kiện | Package | Mô tả |
|---------|---------|--------|
| Tết 2025 | NQMP.Tet2025 | BossTet1, BossTet2, Vòng quay Tết |
| ĐHVT Siêu Hạng | NQMP.DHVTSieuHang | Đại hội siêu hạng, BXH, phần thưởng top |
| ĐHVT 23 | NQMP.DHVT23 | Đại hội cấp 23 |
| Mabu 14H | NQMP.Mabu14H | Farm Mabu 14 tiếng |
| Tám Tháng Ba | NQMP.TamThangBa | Lễ hội 8/3, NuThan, TachVatPham |
| Summer Beach | NQMP.SummerBeach | Sự kiện biển mùa hè |
| Đá Nâng Cấp | NQMP.DaNangCap | Sự kiện tăng tỷ lệ nâng cấp |
| Whis | NQMP.Whis | Sự kiện Whis đặc biệt |
| Cumber | NQMP.Cumber | Sự kiện Cumber |

### 16.2 Mini Game
| Mini Game | File | Mô tả |
|-----------|------|--------|
| Kéo Búa Bao | KeoBuaBao.java | Oẳn tù tì |
| Con Số May Mắn | ConSoMayMan.java / CSMM.java | Đoán số may mắn |
| Câu Cá | CauCa.java | Sự kiện câu cá |

### 16.3 Sự kiện khác
| Sự kiện | Mô tả |
|---------|--------|
| Quốc Khánh | QuocKhanh - Lễ quốc khánh |
| Lửa Thần | LuaThanEvent - Sự kiện lửa thần |
| Nước Mía | NuocMiaEvent - Sự kiện nước mía |

### 16.4 Quản lý sự kiện
- **EventOpen** - Lập lịch sự kiện
- **MainConfig.java** - Cấu hình sự kiện
- **MainUpdate.java** - Cập nhật sự kiện
- **AdminHandle.java** - Admin điều khiển sự kiện
- Phần thưởng tự động theo top

**File chính**: `com.ngocrong.NQMP.*`

---

## 17. HỆ THỐNG BẢNG XẾP HẠNG (Leaderboard) - 15+ BẢNG

### 17.1 Danh sách BXH
| BXH | File | Mô tả |
|-----|------|--------|
| Top Sức mạnh | TopPower.java | Xếp hạng theo power |
| Top Đệ tử | TopDisciplePower.java | Sức mạnh đệ tử |
| Top Đệ tử Mabu | TopDisciplePowerMabu.java | Đệ tử Mabu |
| Top Giết Boss | TopKillBoss.java | Số boss đã giết |
| Top Giết Raiti | TopKillRaiti.java | Số Raiti đã giết |
| Top Raiti | TopRaiti.java | Chuyên Raiti |
| Top Nhiệm vụ | TopTask.java | Số nhiệm vụ hoàn thành |
| Top Thỏi vàng | TopUseGoldbar.java | Thỏi vàng đã dùng |
| Top Trao đổi | TopExchange.java | Số lần trao đổi |
| Top VQTD | TopVQTD.java | Vòng quay thượng đế |
| Top Whis | TopWhis.java | Điểm Whis |
| Top Whis Reward | TopWhisReward.java | Phần thưởng Whis |
| Top ĐHVT SH | TopDHVTSieuHang.java | Siêu hạng |
| Top Tiêu Thỏi Vàng | TopTieuThoiVang.java | Tiêu vàng |
| Top Nước Mía M | TopNuocMiaSizeM.java | Nước mía size M |
| Top Nước Mía XXL | TopNuocMiaSizeXXL.java | Nước mía size XXL |

### 17.2 Phần thưởng BXH
- **AutoReward.java** - Tự động phát thưởng
- **RewardTopDhvtSieuHang** - Thưởng top siêu hạng
- Reset hàng tuần / hàng tháng
- **ExportTop.java** - Xuất dữ liệu BXH

**File chính**: `com.ngocrong.top.*` (23 file)

---

## 18. HỆ THỐNG XÃ HỘI

### 18.1 Bạn bè
| Command | Mô tả |
|---------|--------|
| FRIEND_ADD | Thêm bạn |
| FRIEND_INVITE | Mời kết bạn |
| - | Quản lý danh sách bạn |

### 18.2 Kẻ thù
- Danh sách kẻ thù (ENEMY_LIST)
- Chặn người chơi

### 18.3 Tổ đội (Party)
| Command | Mô tả |
|---------|--------|
| PARTY_INVITE | Mời vào tổ đội |
| PARTY_ACCEPT | Chấp nhận lời mời |
| PARTY_CANCEL | Hủy lời mời |
| PARTY_OUT | Rời tổ đội |
| PLAYER_IN_PARTY | Người chơi trong tổ đội |

### 18.4 Chat
| Loại | Command | Mô tả |
|------|---------|--------|
| Chat map | CHAT_MAP | Chat khu vực |
| Chat riêng | CHAT_PRIVATE | Nhắn riêng |
| Chat thế giới | CHAT_THEGIOI_SERVER/CLIENT | Chat toàn server |
| Chat VIP | CHAT_VIP | Chat VIP |
| Tin nhắn lớn | BIG_MESSAGE | Thông báo lớn |

### 18.5 Voice Chat
- **VoiceChatManager.java** - Quản lý voice chat
- **VoiceGlobalChatService.java** - Voice toàn cầu
- **StoredMessage.java** - Lưu tin nhắn thoại
- **VoiceSetting.java** - Cài đặt voice
- Chat thoại thời gian thực

**File chính**: `com.ngocrong.voicechat.*`

---

## 19. HỆ THỐNG SƯU TẬP & THÀNH TỰU

### 19.1 Thẻ sưu tập
- **Card.java** - Instance thẻ
- **CardTemplate.java** - Định nghĩa thẻ
- Sách sưu tập (collection_book)

### 19.2 Thành tựu
- **Achievement.java** - Instance thành tựu
- **AchievementTemplate.java** - Định nghĩa thành tựu
- Mở khóa & theo dõi tiến độ
- Phần thưởng thành tựu
- UPDATE_ACHIEVEMENT, ACHIEVEMENT command

**File chính**: `com.ngocrong.collection.*`

---

## 20. HỆ THỐNG ĐẶC BIỆT

### 20.1 Hợp thể / Tách thể (Fusion)
- FUSION command
- Cơ chế hợp thể 2 người chơi
- Tách thể sau thời gian
- Cooldown (timeAtSplitFusion)

### 20.2 Cây Ma Thuật (Magic Tree)
- MAGIC_TREE command
- Phần thưởng AFK
- Cây phát triển theo thời gian

### 20.3 Bùa Hộ Mệnh (Amulet)
- Amulet.java - Instance bùa
- Tăng chỉ số thụ động
- Chế tạo bùa

### 20.4 Gift Code
- GiftCodeData - Mã quà tặng
- GiftHistoryData - Lịch sử sử dụng
- Phần thưởng: Vàng, Ngọc, Item

### 20.5 Hiệu ứng (Effect)
| File | Mô tả |
|------|--------|
| Effect.java | Instance hiệu ứng |
| EffectTemplate.java | Định nghĩa hiệu ứng |
| EffectChar.java | Hiệu ứng nhân vật |
| AmbientEffect.java | Hiệu ứng môi trường |
| Buff/Debuff | Tăng/Giảm chỉ số |

### 20.6 Sức mạnh chiến đấu
- **PowerInfo.java** - Tính toán power level
- **PowerLimitMark.java** - Mốc sức mạnh
- POWER_INFO command

### 20.7 Di chuyển & Dịch chuyển
| Command | Mô tả |
|---------|--------|
| TRANSPORT | Di chuyển nhanh |
| MAP_TRASPORT | Dịch chuyển map |
| TELEPORT | Dịch chuyển tức thì |
| Waypoint.java | Điểm đánh dấu |

### 20.8 NPC
- NpcTemplate.java - Định nghĩa NPC
- Hội thoại NPC
- NPC shop
- NPC nhiệm vụ
- NPC chiến đấu

### 20.9 Drop Rate
- DropRateService.java - Tính tỷ lệ rơi đồ
- Cấu hình tỷ lệ theo mob/boss
- API quản lý (DropRateController)

**File chính**: `com.ngocrong.model.*`, `com.ngocrong.effect.*`

---

## 21. HỆ THỐNG ADMIN & BẢO MẬT

### 21.1 Admin
| Chức năng | Mô tả |
|-----------|--------|
| AdminHandle.java | Quản trị sự kiện/server |
| ItemCMS_Service.java | Console quản lý item |
| MainConfig.java | Cấu hình game |
| MainUpdate.java | Cập nhật server |
| ServerMaintenance.java | Chế độ bảo trì |

### 21.2 Bảo mật
| Chức năng | Mô tả |
|-----------|--------|
| ECC Encryption | Mã hóa Elliptic Curve |
| Matrix Challenge | Xác thực PC/Mobile |
| MultiLayerMessageHandler | Mã hóa nhiều lớp |
| SecurityConfig | Cấu hình bảo mật API |

### 21.3 Anti-Cheat
| Command | Mô tả |
|---------|--------|
| CHECK_MOVE | Kiểm tra di chuyển |
| SET_POS | Xác minh vị trí |
| CHECK_CONTROLLER | Kiểm tra controller |
| CHECK_MAP | Kiểm tra map hợp lệ |
| MOB_CAPCHA | Captcha chống bot |

### 21.4 Thông báo
- **TelegramBotSender** - Bot Telegram thông báo admin
- Server alerts
- Player alerts

### 21.5 REST API (Port 1707)
| Controller | Mô tả |
|------------|--------|
| UserController.java | Quản lý user |
| ServerController.java | Thông tin server |
| DropRateController.java | Quản lý tỷ lệ rơi đồ |

### 21.6 Thống kê
- **StatisticService.java** - Thống kê server
- **CCUData** - Số người chơi đồng thời
- Theo dõi login/logout
- Thời gian chơi (timePlayed)

**File chính**: `com.ngocrong.api.*`, `com.ngocrong.security.*`, `com.ngocrong.statistic.*`

---

## 22. DATABASE: `hunr_2025` (MySQL)

### 22.1 Kết nối
```
Host: localhost
Port: 3306
User: root
Database: hunr_2025
Pool: HikariCP (max: 128, min idle: 32)
Dialect: MySQL 8
```

### 22.2 Bảng dữ liệu (48+ bảng)

#### Tài khoản & Nhân vật
| Bảng | Mô tả | Trường chính |
|------|--------|--------------|
| nr_user | Tài khoản | id, username, password, status, gold_bar, role, activated |
| nr_player | Nhân vật | id, user_id, name, gender, class_id, head, task, gold, gem, gem_lock, item_bag, item_body, item_box, map, skill, info, clan, friend, enemy... |
| nr_security | Bảo mật PC | id, versionPC, modPC |

#### Bang hội
| Bảng | Mô tả | Trường chính |
|------|--------|--------------|
| nr_clan | Bang hội | id, name, abbreviation, leader_id, slogan, image_id, level, clan_point, power_point, max_member |
| nr_clan_member | Thành viên bang | id, clan_id, player_id, name, role, power_point, donate, clan_point |

#### Template Game
| Bảng | Mô tả |
|------|--------|
| nr_item | Định nghĩa item |
| nr_item_option_template | Template option item |
| nr_skill | Định nghĩa skill |
| nr_skill_option_template | Template option skill |
| nr_skill_disciple | Skill đệ tử |
| nr_special_skill | Skill đặc biệt |
| nr_task | Định nghĩa nhiệm vụ |
| nr_achievement | Định nghĩa thành tựu |
| nr_mob_template | Template mob |
| nr_npc_template | Template NPC |
| nr_map | Định nghĩa map |

#### Hệ thống game
| Bảng | Mô tả |
|------|--------|
| nr_disciple | Dữ liệu đệ tử |
| nr_consignment_shop | Ký gửi |
| nr_gift_code | Mã quà tặng |
| nr_gift_code_history | Lịch sử gift code |
| nr_mabu_egg | Trứng Mabu |
| nr_whis | Training Whis |
| nr_drop_rate | Tỷ lệ rơi đồ |
| nr_lucky_wheel | Vòng quay may mắn |
| nr_collection_book | Sách sưu tập |

#### Sự kiện & BXH
| Bảng | Mô tả |
|------|--------|
| nr_event_open | Sự kiện đang mở |
| nr_event_vqtd | Vòng quay thượng đế |
| nr_top_dhvt_sieu_hang_1 | BXH ĐHVT siêu hạng |
| nr_top_superrank | BXH siêu hạng |
| nr_dhvt_sieu_hang_reward | Phần thưởng ĐHVT |

#### Lịch sử & Thống kê
| Bảng | Mô tả |
|------|--------|
| history_receive_goldbar | Lịch sử thỏi vàng |
| nr_history_trade | Lịch sử giao dịch |
| nr_statistic | Thống kê CCU |
| nr_statistic_server | Thống kê server |

#### Hình ảnh & Hiệu ứng
| Bảng | Mô tả |
|------|--------|
| nr_skill_paint | Hiệu ứng skill |
| nr_effect | Hiệu ứng game |
| nr_effect_data | Data hiệu ứng |
| nr_image | Hình ảnh |
| nr_image_by_name | Tra cứu hình ảnh |
| nr_part | Bộ phận nhân vật |
| nr_dart | Phi tiêu |
| nr_arrow | Mũi tên |
| nr_caption | Caption UI |
| nr_background_item | Item nền |
| nr_power | Dữ liệu sức mạnh |
| nr_others | Config game |
| nr_game_info | Thông tin game |

### 22.3 Repository (23 file)
```
PlayerDataRepository        UserDataRepository
ClanDataRepository           ClanMemberDataRepository
GiftCodeDataRepository       GiftCodeHistoryDataRepository
DiscipleDataRepository       HistoryGoldBarRepository
HistoryTradeRepository       ConsignmentItemDataRepository
CCUDataRepository            StatisticServerRepository
TopSuperRankRepository       WhisDataRepository
DropRateRepository           DHVTSieuHangRepository
DhvtSieuHangRewardRepository EventOpenRepository
EventVQTD                    GameEventRepository
MabuEggRepository            SecurityRepository
GameRepository (singleton)
```

---

## 23. CẤU HÌNH SERVER

### 23.1 application.properties
```properties
# Server
server.id=1
server.name=Ngoc Rong
server.port=1707 (API)
game.port=14445
game.host=127.0.0.1

# Game Balance
exp.multiplier=5x
max.item.quantity=1,000,000

# Versioning
version.data=1
version.items=1
version.maps=4
version.skills=1

# Database
spring.datasource.url=jdbc:mysql://localhost:3306/hunr_2025
spring.datasource.hikari.maximum-pool-size=128
spring.datasource.hikari.minimum-idle=32

# Telegram Bot
telegram.bot.enabled=true
```

### 23.2 config.ini (Tỷ lệ nâng sao)
| Sao | Tỷ lệ | Bonus | Chi phí |
|-----|--------|-------|---------|
| 1 | 80% | 50% | 100M |
| 2 | 55% | 20% | 200M |
| 3 | 30% | 10% | 400M |
| 4 | 15% | 2% | 700M |
| 5 | 10% | 0.5% | 1B |
| 6 | 7% | 0.3% | 2B |
| 7 | 5% | 0.2% | 5B |
| 8 | 3% | 0.1% | 10B |
| 9 | 2% | 0.05% | 20B |
| 10 | 1% | 0.02% | 50B |
| 11 | 0.5% | 0.01% | 100B |
| 12 | 0.2% | 0.005% | 200B |
| 13 | 0.1% | 0.003% | 300B |
| 14 | 0.05% | 0.001% | 400B |
| 15 | 0.01% | 0.0005% | 500B |
| 16 | 0.005% | 0.0002% | 700B |

### 23.3 Batch Scripts
| File | Mô tả |
|------|--------|
| run.bat | Khởi động server |
| build.bat | Build Maven |
| autoRun.bat | Tự động restart khi crash |
| autoGoldbar.bat | Xử lý thỏi vàng tự động |
| backupsql.bat | Backup database |
| check_gold.bat | Kiểm tra vàng |

---

## 24. KIẾN TRÚC DỰ ÁN

### 24.1 Package Structure
```
com.ngocrong/
├── Main.java                 # Entry point (Spring Boot)
├── NQMP/                     # Event & Special Systems (15+ sub-packages)
│   ├── AdminHandle.java
│   ├── Cumber/
│   ├── DaNangCap/
│   ├── DHVT23/
│   ├── DHVTSieuHang/
│   ├── DHVT_SH/
│   ├── Event/
│   ├── Mabu14H/
│   ├── SummerBeach/
│   ├── TamThangBa/
│   ├── Tet2025/
│   └── Whis/
├── api/                      # REST API (3 controllers)
├── bot/                      # NPC Bots & Bosses (60+ files)
│   └── boss/                 # Boss implementations
│       ├── android/
│       ├── Cell/
│       ├── dhvt23/
│       ├── fide/
│       ├── future/
│       ├── karin/
│       ├── mabu/
│       ├── nguhanhson/
│       ├── teambojack/
│       ├── teamhaitac/
│       └── Zamasu/
├── calldragon/               # Dragon Summoning (3 files)
├── clan/                     # Guild System (8 files)
├── collection/               # Card Collection (2 files)
├── combine/                  # Crafting System (25+ files)
├── consts/                   # Constants (8 files)
├── crackball/                # Dragon Ball Crack (2 files)
├── data/                     # Data Entities (20+ files)
├── effect/                   # Effects & Visuals (10+ files)
├── event/                    # Event Base
├── item/                     # Item System (10+ files)
├── lib/                      # Utilities (2 files)
├── lucky/                    # Gacha System (6 files)
├── map/                      # Map System (30+ files)
│   ├── expansion/
│   │   └── blackdragon/
│   └── tzone/                # Instance Zones (25+ files)
├── mob/                      # Monster System (10+ files)
├── model/                    # Game Models (30+ files)
├── network/                  # Network Layer (10+ files)
├── repository/               # Data Access (23 files)
├── security/                 # Security (5 files)
├── server/                   # Server Core (10+ files)
├── shop/                     # Commerce (5 files)
├── skill/                    # Skill System (12+ files)
├── statistic/                # Analytics (4 files)
├── task/                     # Quest System (3 files)
├── top/                      # Leaderboards (23 files)
├── user/                     # Player System (15+ files)
│   └── func/                 # Player Functions
├── util/                     # Utilities
└── voicechat/                # Voice Chat (10 files)
```

### 24.2 Tech Stack
| Thành phần | Công nghệ |
|------------|-----------|
| Framework | Spring Boot |
| ORM | Spring Data JPA / Hibernate |
| Database | MySQL 8 (HikariCP pool) |
| Protocol | Custom Binary Protocol |
| Security | ECC + Matrix Challenge |
| Build | Maven |
| Notification | Telegram Bot |
| Logging | Log4j |

### 24.3 Tổng kết
| Metric | Số lượng |
|--------|----------|
| Java files | 472+ |
| Packages | 33+ |
| Boss | 50+ |
| Mob | 85+ |
| Map | 100+ |
| Item | 1000+ |
| Skill | 50+ |
| Database tables | 48+ |
| Repositories | 23 |
| Command types | 130+ |
| Combine types | 25+ |
| Leaderboards | 15+ |
| Events | 15+ |
| Instance zones | 25+ |

---

> **Tài liệu tạo tự động** - Thống kê toàn bộ dự án HUNR_Server78
> **Phiên bản**: 1.0
