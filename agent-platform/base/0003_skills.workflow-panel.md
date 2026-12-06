## Skill 如何编辑、发布并切换文件 {#skill-flow-panel span=12}

四张图分别展开进入编辑、发布事务、运行时重载和管理端编辑。点击“逐条看消息”按顺序跟踪调用，或打开交互图查看参与者与消息。

@diagram sequence id=seq-skill-edit-tight source=0003_skills.seq-skill-edit.tight.json title="进入持久草稿"

@steps id=seq-skill-edit-tight-steps
| seq-skill-edit-tight-step-1 | 进入编辑 | 检查可编辑权限；已有草稿直接复用。 | seq-skill-edit-tight | | | m1 |
| seq-skill-edit-tight-step-2 | 复制到 PVC | 仅配置 draftBase 且尚无草稿时复制，并切换入口。 | seq-skill-edit-tight | | | m3 |
| seq-skill-edit-tight-step-3 | 创建编辑锁 | 锁随草稿保存在 PVC；重载遇锁会跳过。 | seq-skill-edit-tight | | | m5 |

@diagram sequence id=seq-skill-publish-tight source=0003_skills.seq-skill-publish.tight.json title="发布 native Skill"

@steps id=seq-skill-publish-tight-steps
| seq-skill-publish-tight-step-1 | 打包草稿 | 复制到临时快照，再打包；编辑锁不进入版本包。 | seq-skill-publish-tight | | | m4 |
| seq-skill-publish-tight-step-2 | 发布事务 | 插入版本、切活跃指针和清空草稿在同一事务内。 | seq-skill-publish-tight | | | m11 |
| seq-skill-publish-tight-step-3 | 退出编辑 | 只删编辑锁；此时不保证已经切回 /tmp。 | seq-skill-publish-tight | | | m16 |

@diagram sequence id=seq-skill-reload-tight source=0003_skills.seq-skill-reload.tight.json title="从 PVC 切回运行缓存"

@steps id=seq-skill-reload-tight-steps
| seq-skill-reload-tight-step-1 | 检查编辑锁 | 有锁跳过；无锁才请求活跃版本。 | seq-skill-reload-tight | | | m4 |
| seq-skill-reload-tight-step-2 | 回收持久草稿 | 仅下载完整包并再次确认无锁后执行。 | seq-skill-reload-tight | | | m7 |
| seq-skill-reload-tight-step-3 | 更新运行入口 | 链接切回 /tmp，并记录版本 ETag。 | seq-skill-reload-tight | | | m10 |

@diagram sequence id=seq-library-edit-tight source=0003_skills.seq-library-edit.tight.json title="库草稿与临时工作目录"

@steps id=seq-library-edit-tight-steps
| seq-library-edit-tight-step-1 | 读取权威基线 | 数据库草稿优先，其次活跃包，最后为空目录。 | seq-library-edit-tight | | | m4 |
| seq-library-edit-tight-step-2 | 先改本地文件 | 重打包写库成功才算草稿持久化。 | seq-library-edit-tight | | | m6 |
| seq-library-edit-tight-step-3 | 发布并清理 | 提交版本事务后清理 scratch 与 sentinel。 | seq-library-edit-tight | | | m13 |

@callout level=warning title="发布与本地应用是两个时间点"
| 发布通知早于 stop-edit，第一次重载可能因编辑锁而跳过。后续成功下载完整包的 load 才回收 PVC 草稿。304 分支不会回收。 |

首次发布通过 uploadSkill 创建来源、Skill 和初始版本。Git 来源使用同步入口。Workspace 文件草稿不会与管理端的库草稿实时双向同步。
