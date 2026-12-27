# 天翼云盘签到记录

[![签到状态](https://github.com/zhougengxu1990/189pan_checkin/actions/workflows/main.yml/badge.svg)](https://github.com/zhougengxu1990/189pan_checkin/actions/workflows/main.yml) [![项目主页](https://img.shields.io/badge/GitHub-项目主页-blue?logo=github)](https://github.com/zhougengxu1990/189pan_checkin)

**最后更新:** 2026-12-28 02:35:05 CST

## 快速导航

- 🔄 [查看Action运行记录](https://github.com/zhougengxu1990/189pan_checkin/actions)
- 📋 [查看最新运行](https://github.com/zhougengxu1990/189pan_checkin/actions/runs/52153286794)
- 🏠 [返回项目主页](https://github.com/zhougengxu1990/189pan_checkin)
- ⚙️ [手动触发签到](https://github.com/zhougengxu1990/189pan_checkin/actions/workflows/main.yml)

## 签到详情

# 天翼云盘自动签到抽奖程序

## 执行概览
- **启动时间**: 2026-12-28 02:35:06
- **账户数量**: 1 个

## 账户1
登录过程出错: HTTPSConnectionPool(host='m.cloud.189.cn', port=443): Max retries exceeded with url: /udb/udb_login.jsp?pageId=1&pageKey=default&clientType=wap&redirectURL=https://m.cloud.189.cn/zhuanti/2021/shakeLottery/index.html (Caused by NewConnectionError("HTTPSConnection(host='m.cloud.189.cn', port=443): Failed to establish a new connection: [Errno 101] Network is unreachable"))
### 执行结果
- **登录状态**: 登录失败
- **签到结果**: 

---
## 执行统计
- **结束时间**: 2026-12-28 02:39:35
- **运行时长**: 269.70 秒

✅ **所有账户处理完成！**
Traceback (most recent call last):
  File "/home/runner/work/189pan_checkin/189pan_checkin/./main.py", line 439, in <module>
    main()
  File "/home/runner/work/189pan_checkin/189pan_checkin/./main.py", line 435, in main
    send_telegram_results(all_results)
  File "/home/runner/work/189pan_checkin/189pan_checkin/./main.py", line 329, in send_telegram_results
    f"📅 时间：{end_time.strftime('%Y-%m-%d %H:%M:%S')}",
                ^^^^^^^^
NameError: name 'end_time' is not defined
签到脚本执行出错
