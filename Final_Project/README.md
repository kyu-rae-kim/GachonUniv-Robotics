# 0. 프로젝트 #2 개요
`nav_to.xml` Behavior Tree를 수정하여 자율주행 중 Localization 실패 또는 장애물 등의 원인으로 경로 계획에 실패하는 상황이 발생했을 때, 상황에 적합한 최적의 Recovery 행동을 신속하게 수행할 수 있도록 설계한다.

테스트는 Gazebo의 custom_world 환경에서 진행한다. RViz2에서 Initial Pose를 의도적으로 잘못 설정하거나 Gazebo 시뮬레이션 환경에서 주행 경로에 장애물을 추가하여 자율주행 실패 상황을 재현한다. 이후 설계한 Behavior Tree가 상황에 따라 적절한 Recovery 동작을 수행하여 Localization을 재수행하고 경로를 재계획함으로써 자율주행을 정상적으로 재개할 수 있는지 테스트한다.

평가는 시연 영상에서 확인되는 복구 성능과 함께 Behavior Tree의 설계 완성도 및 예외 상황에 대한 대응 능력을 종합적으로 평가한다.

### 결과물
1. `nav_to.xml` 파일
2. 시연 영상
3. README.md
    - 수정한 Behavior Tree 스크린샷
    - Behavior Tree 해석
    - 실행 방법
    - 각 파일(특히 `.yaml`파일과 `.launch.py`파일) 세부 설명
    - 그 외 필수 프로젝트 README 조건

<br>

---
---

<br>

# 1. 패키지 생성
### 패키지 이름: 11_bt

<br>

---

<br>

# 2. 폴더 생성
### 폴더는 `original`, `edit` 폴더로 총 2개

- `original` 폴더에는 `/opt` 폴더에서 복사해온 원본. 수정하지 않고 원본 유지. (복구용 & 참고용)
- `edit` 폴더에는 `/opt` 폴더에서 원본 파일들을 복사해 온 뒤 수정할 파일들.

```text
robot_navigation/
└── colcon_ws/
    └── src/
        └── 11_bt/
            └── behavior_trees/
                ├── original/
                └── edit/
```

```bash
cd ~/robot_navigation/colcon_ws/src/11_bt
mkdir -p behavior_trees/original behavior_trees/edit
```

<br>

---

<br>

# 3. Behavior Tree 파일 복사
```bash
cd ~/robot_navigation/colcon_ws/src/11_bt

cp /opt/ros/jazzy/share/nav2_behavior_tree/nav2_tree_nodes.xml behavior_trees/original/
cp /opt/ros/jazzy/share/nav2_bt_navigator/behavior_trees/navigate_to_pose_w_replanning_and_recovery.xml behavior_trees/original/
cp /opt/ros/jazzy/share/nav2_bt_navigator/behavior_trees/navigate_through_poses_w_replanning_and_recovery.xml behavior_trees/original/

cd behavior_trees/
cp -r original/* edit/
```

<br>

---

<br>

# 4. `edit/` 폴더의 수정할 파일들 이름 변경

```bash
cd ~/robot_navigation/colcon_ws/src/11_bt/behavior_trees/edit/

mv navigate_to_pose_w_replanning_and_recovery.xml nav_to.xml
mv navigate_through_poses_w_replanning_and_recovery.xml nav_thru.xml
```

<br>

---

<br>

# 5. 수업가이드 42번
- `10_costmap/config/`에서 `nav2_params.yaml` 파일을 `11_bt/config/` 폴더로 복사
- `11_bt/config/nav2_params.yaml` 파일 열기
- 54번째줄 밑에 2줄 추가 (수업가이드 42번)

<br>

---

<br>

# 6. Groot2에서 Behavior Tree 수정 (오직 nav_to.xml만 수정)

### Groot2 설정
- 설정에서 Editor탭의 "Always omit ports in the XML, if the field in the editor is left empty" 항목 활성화

### Behavior Tree 파일 열기
- "Open File" -> `~/robot_navigation/colcon_ws/src/11_bt/behavior_trees/edit/nav2_tree_nodes.xml` 열기
- (`nav2_tree_nodes.xml` 열어둔 상태로) "Open File" -> `~/robot_navigation/colcon_ws/src/11_bt/behavior_trees/edit/nav_to.xml` 열기
- 화면 좌측 하단에 설정 아이콘 2칸 위 아이콘 클릭하여 Vertical/Horizontal 모드 취향껏 선택

### Behavior Tree 수정
- 화면 좌측에 Action/Condition/Control/Decorator 카테고리에서 원하는 항목 드래그하여 화면에 놓기
- 연결할 부모 output 점에서 드래그하여 자식 input 점으로 연결

### 완성된 파일 저장
- 좌측 Project에 `nav_to` 우클릭
- "Save"
- 수정하며 실시간으로 xml 파일 보려면 `nav_to` 우클릭 후 "Show XML preview"

<br>

---

<br>

# 7. 빌드 후 테스트
```bash
ros2 launch 9_navigation my_nav_world.launch.py
rviz2
ros2 launch 11_bt nav_bringup_bt.launch.py map:=$HOME/robot_navigation/colcon_ws/map/custom_world.yaml use_sim_time:=true autostart:=true
```