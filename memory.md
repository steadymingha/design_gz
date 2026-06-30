그리퍼 제어용 파일 리스트

모두 design_gz/gripper/ 아래 (+ 편집용 blend):

파일: gripper/model.sdf
내용: 모델 본체 — base_link(고정) + finger_link(이동) +
  finger_joint(prismatic, X축) + 충돌(box/cylinder
  프리미티브) + 관성
────────────────────────────────────────
파일: gripper/model.config
내용: Gazebo 모델 메타데이터 (model://gripper로 인식)
────────────────────────────────────────
파일: gripper/meshes/base.dae
내용: 고정부 비주얼 (flange+body+L죠+pad)
────────────────────────────────────────
파일: gripper/meshes/finger.dae
내용: 이동 푸셔+pad 비주얼
────────────────────────────────────────
파일: gripper/README.md
내용: 조인트·마운트·제어 방법 안내
────────────────────────────────────────
파일: gripper_source.blend
내용: 편집용 Blender 원본 (형상 바꾸면 여기서 재export)

핵심 제어 정보

- 조인트: finger_joint (prismatic, 축 +X)
  - +X=닫힘(립 쪽), −X=열림 / 0 = 8.1cm 상자 클램프 상태
  - 범위: −0.05(약 5cm 열림) ~ +0.07(빈 상태 완전 닫힘), effort 60N, vel 0.1m/s
- 마운트: flange 윗면 z=+0.1443m 에 로봇 손목을 fixed joint로 연결
- 그립 = 툴축 중앙 (상자가 flange 직하 → 모멘트 최소)

실제 구동(컨트롤러)

모델은 finger_joint를 노출만 합니다. 스택에 맞춰 붙이세요:
- ros2_control(Gazebo Classic): gazebo_ros2_control + GripperActionController를 finger_joint에 연결 (보통 팔 URDF에 통합)
- MoveIt: finger_joint를 gripper group / GripperCommand로
- 빠른 테스트: Gazebo 조인트 패널/gazebo_ros API로 직접 위치 지정

▎ GAZEBO_MODEL_PATH에 design_gz/ 포함해야 model://gripper 가 풀립니다.


/home/user/.claude/projects/-home-user-workspace-design-gz/memory/

현재 들어있는 파일들:

┌───────────────────────────────┬──────────────────┐
│             파일              │       내용       │
├───────────────────────────────┼──────────────────┤
│ MEMORY.md                     │ 인덱스(목록) —   │
│                               │ 매 세션 로드됨   │
├─────────────────────┤
│                               │ design_gz 구조,  │
│ project-gazebo-sim.md         │ Blender+gz       │
│                               │ 워크플로         │
├───────────────────────────────┼──────────────────┤
│ shelf-box-box/ 모델 │
│                               │  치수·배치       │
├─────────────────────┤
│                               │ Gazebo Classic   │
│ gazebo-runS Humble  │
│                               │ 환경             │
├─────────────────────┤
│ gripper-asset.md              │ 방금 만든 그리퍼 │
│                               │  정보            │
├─────────────────────┤
│ prefers-decisive-action.md    │ 작업 방식 선호   │
└───────────────────────────────┴──────────────────┘

확인하시려면

! ls -la /hoe-user-workspace-design-gz/memory/