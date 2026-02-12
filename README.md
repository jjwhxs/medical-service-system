### 系统介绍
基于SpringBoot和Vue实现的医疗服务系统采用前后端分离的架构方式。系统设计了三种角色，分别是患者、医生、管理员。患者可以在系统中进行注册、登录、首页、科室介绍、医生介绍、预约挂号、我的预约、就诊记录、个人中心等功能模块的操作。医生可以在系统中进行登录、首页、患者管理、个人信息、排班管理、预约管理、就诊记录管理、处方管理等功能模块的操作。管理员可以在系统中进行登录、首页、用户管理、患者管理、个人信息、科室管理、医生管理、药品管理、药品分类管理、排班管理、预约管理、就诊记录管理、处方管理等功能模块的操作。

### 技术选型
开发工具：idea2022.3+webstorm2021.1

运行环境：jdk17+maven3.6.3+mysql8.0+nodejs18.16.0

服务端技术：springboot+mybatis-plus+jwt+fastjson+spring-security

前端技术：html+css+vue+axios+element-ui+echarts

### 成果展示
系统登录/注册
<img width="1900" height="1024" alt="系统注册登录" src="https://github.com/user-attachments/assets/37ab68bf-e173-46e0-a1d3-4c7d2df8f70e" />

前台系统->首页
<img width="1910" height="1597" alt="前台系统-首页" src="https://github.com/user-attachments/assets/20c05ce6-585f-4e09-85d2-5f793f8a96d2" />

前台系统->科室介绍
<img width="1910" height="2237" alt="前台系统-科室介绍" src="https://github.com/user-attachments/assets/2e139793-f081-4240-ac72-92bacbc02d8a" />

前台系统->医生介绍
<img width="1910" height="1456" alt="前台系统-医生介绍" src="https://github.com/user-attachments/assets/33134a5a-10f4-4950-b897-4e321a2962e2" />

前台系统->预约挂号
<img width="1910" height="2475" alt="前台系统-预约挂号" src="https://github.com/user-attachments/assets/01011c62-c46f-49e2-bc02-d10d5d91a30e" />

前台系统->我的预约
<img width="1910" height="1752" alt="前台系统-我的预约" src="https://github.com/user-attachments/assets/dab1d617-f414-4e41-b474-542c8584fe2d" />

前台系统->就诊记录
<img width="1910" height="2127" alt="前台系统-就诊记录" src="https://github.com/user-attachments/assets/86b5364f-d975-4a7e-a29d-c30c58f1eb0f" />

后台系统->用户管理
<img width="1911" height="1190" alt="后台系统-用户管理" src="https://github.com/user-attachments/assets/c437e256-9d69-498b-92a3-b63a0d42d3d0" />

### 源码展示
@Tag(name = "预约管理接口")

@RestController

@RequestMapping("/appointment")

public class AppointmentController {

    private static final Logger LOGGER = LoggerFactory.getLogger(AppointmentController.class);
    
    @Resource
    private AppointmentService appointmentService;
    
    @Resource
    private PatientService patientService;
    
    @Resource
    private DoctorService doctorService;

    @Operation(summary = "新增预约")
    @PostMapping
    public Result<?> createAppointment(@RequestBody Appointment appointment) {
        LOGGER.info("新增预约: patientId={}, doctorId={}, scheduleId={}", appointment.getPatientId(), 
        appointment.getDoctorId(), appointment.getScheduleId());
        Appointment newAppointment = appointmentService.createAppointment(appointment);
        return Result.success(newAppointment);
    }
    
    @Operation(summary = "取消预约")
    @PutMapping("/cancel/{id}")
    public Result<?> cancelAppointment(@PathVariable Long id) {
        LOGGER.info("取消预约: id={}", id);
        appointmentService.cancelAppointment(id);
        return Result.success();
    }
    
    @Operation(summary = "获取预约详情")
    @GetMapping("/{id}")
    public Result<?> getAppointmentById(@PathVariable Long id) {
        Appointment appointment = appointmentService.getAppointmentById(id);
        return Result.success(appointment);
    }
    
    @Operation(summary = "分页查询预约列表")
    @GetMapping("/page")
    public Result<?> getAppointmentsByPage(
            @RequestParam(required = false) Long patientId,
            @RequestParam(required = false) Long doctorId,
            @RequestParam(required = false) String patientName,
            @RequestParam(required = false) String doctorName,
            @RequestParam(required = false) @DateTimeFormat(iso = DateTimeFormat.ISO.DATE) LocalDate startDate,
            @RequestParam(required = false) @DateTimeFormat(iso = DateTimeFormat.ISO.DATE) LocalDate endDate,
            @RequestParam(required = false) Integer status,
            @RequestParam(defaultValue = "1") Integer currentPage,
            @RequestParam(defaultValue = "10") Integer size) {
        LOGGER.info("分页查询预约列表: patientId={}, doctorId={}, patientName={}, doctorName={}, startDate={}, endDate={}, status={}, currentPage={}, size={}", patientId, doctorId, patientName, doctorName,      
        startDate, endDate, status, currentPage, size);
        Page<Appointment> page = appointmentService.getAppointmentsByPage(patientId, doctorId, patientName,  
        doctorName, startDate, endDate, status, currentPage, size);
        return Result.success(page);
    }
    
    @Operation(summary = "获取当前患者预约列表")
    @GetMapping("/my")
    public Result<?> getMyAppointments() {
        Patient currentPatient = patientService.getCurrentPatient();
        if (currentPatient != null) {
            return Result.success(appointmentService.getAppointmentsByPatient(currentPatient.getId()));
        } else {
            return Result.error("未找到患者信息");
        }
    }
    
    @Operation(summary = "获取当前医生预约列表")
    @GetMapping("/my-doctor")
    public Result<?> getMyDoctorAppointments(
            @RequestParam(required = false) @DateTimeFormat(iso = DateTimeFormat.ISO.DATE) LocalDate date) {
        try {
            // 获取当前登录用户
            Long userId = JwtTokenUtils.getCurrentUserId();
            if (userId == null) {
                return Result.error("未登录");
            }
            
            // 获取医生信息
            Doctor doctor = doctorService.getDoctorByUserId(userId);
            if (doctor == null) {
                return Result.error("未找到医生信息");
            }
            
            return Result.success(appointmentService.getAppointmentsByDoctor(doctor.getId(), date));
        } catch (Exception e) {
            LOGGER.error("获取当前医生预约列表失败", e);
            return Result.error("获取预约列表失败: " + e.getMessage());
        }
    }
    
    @Operation(summary = "获取医生预约列表")
    @GetMapping("/doctor/{doctorId}")
    public Result<?> getAppointmentsByDoctor(
            @PathVariable Long doctorId,
            @RequestParam(required = false) @DateTimeFormat(iso = DateTimeFormat.ISO.DATE) LocalDate date) {
        return Result.success(appointmentService.getAppointmentsByDoctor(doctorId, date));
    }
    
} 

### 账号地址及其它说明
1、地址说明

登录页：http://localhost:3001/

2、账号说明

患者：patient1/123456

医生：doctor1/123456

管理员：admin/123456

3、目录结构展示

<img width="711" height="174" alt="目录结构展示" src="https://github.com/user-attachments/assets/b9629f52-35fa-4f79-a0a7-ea87bba2a961" />

4、项目结构展示

<img width="1215" height="515" alt="项目结构展示" src="https://github.com/user-attachments/assets/83e26e90-85a1-40ae-8f05-5af4855eeee2" />

5、运行步骤

1）创建数据库、导入sql脚本 

2）修改application.properties中的数据库配置文件，启动服务端

3）在前端工程根目录下打开cmd，执行npm install下载依赖

4）下载完毕后启动前端npm run dev，访问端口

### 获取方式(可远程调试)
访问链接：https://mbd.pub/o/bread/mbd-YZWam5xqZQ==

若资源获取失败，可添加happy35596339(vx)或2061772307(qq)进行交流
