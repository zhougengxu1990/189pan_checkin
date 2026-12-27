# 天翼云盘签到记录

[![签到状态](https://github.com/zhougengxu1990/189pan_checkin/actions/workflows/main.yml/badge.svg)](https://github.com/zhougengxu1990/189pan_checkin/actions/workflows/main.yml) [![项目主页](https://img.shields.io/badge/GitHub-项目主页-blue?logo=github)](https://github.com/zhougengxu1990/189pan_checkin)

**最后更新:** 2026-12-28 02:46:17 CST

## 快速导航

- 🔄 [查看Action运行记录](https://github.com/zhougengxu1990/189pan_checkin/actions)
- 📋 [查看最新运行](https://github.com/zhougengxu1990/189pan_checkin/actions/runs/52154644876)
- 🏠 [返回项目主页](https://github.com/zhougengxu1990/189pan_checkin)
- ⚙️ [手动触发签到](https://github.com/zhougengxu1990/189pan_checkin/actions/workflows/main.yml)

## 签到详情

# 天翼云盘自动签到抽奖程序

## 执行概览
- **启动时间**: 2026-12-28 02:46:17
- **账户数量**: 1 个

## 账户1
没有找到登录链接
### 执行结果
- **登录状态**: 登录失败
- **签到结果**: 

---
## 执行统计
- **结束时间**: 2026-12-28 02:46:21
- **运行时长**: 3.52 秒

✅ **所有账户处理完成！**
Traceback (most recent call last):
  File "/home/runner/work/189pan_checkin/189pan_checkin/./main.py", line 439, in <module>
    main()
  File "/home/runner/work/189pan_checkin/189pan_checkin/./main.py", line 435, in main
    send_telegram_results(all_results)
  File "/home/runner/work/189pan_checkin/189pan_checkin/./main.py", line 378, in send_telegram_results
    send_telegram_message("\n".join(message_lines))
    ^^^^^^^^^^^^^^^^^^^^^
NameError: name 'send_telegram_message' is not defined. Did you mean: 'do_send_telegram_message'?
签到脚本执行出错
