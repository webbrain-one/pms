# pms Property Management System

## System Description
The project began with a requirement analysis to define the functional requirements for each role, followed by the creation of system use case diagrams and the writing of use case specifications.

The system includes basic residential community services such as complaint management, announcement management, personnel management, and payment management. It aims to provide convenient online services for property managers and community homeowners.

The project adopts a decoupled frontend and backend architecture. The backend is developed using the SpringBoot and SpringCloud technology stacks, with MySQL and Redis used for databases. Middleware includes xxl-job for task scheduling and MinIO for file management. Nginx is used as a reverse proxy on the server side.

The main microservices are divided into: Comprehensive Form Microservice, Personnel Management Microservice, Payment System Microservice, and Gateway Microservice. The frontend is developed using Vue + TypeScript + Vite, with ElementUI used for page development. Finally, black-box testing was conducted to verify that the system's functions are robust.

## Technologies Involved
### Frontend
- Vue
- ElementUI
- axios

### Backend
- SpringBoot
- SpringCloud
- MyBatisPlus
- MySQL
- Redis
- MinIO
- Xxl-job
- Nginx
- JWT

### Code Management
- git

## Responsibilities:
1. Responsible for database design;
2. Responsible for drawing system use case diagrams, dynamic modeling, and static modeling;
3. Responsible for writing backend code;
4. Responsible for writing frontend code;
5. Responsible for writing use case tests and documenting Swagger API archives;
6. Responsible for frontend and backend testing and joint debugging;
7. Used Postman for API testing and JMeter for stress testing.

---
## Database E-R Diagram
![ER Diagram](./img/数据库.png)

---
### Responsibilities:
1. Responsible for database design;
2. Responsible for drawing system use case diagrams, dynamic modeling, and static modeling;
3. Responsible for writing backend code;
4. Responsible for writing frontend code;
5. Responsible for writing use case tests and documenting Swagger API archives;
6. Responsible for frontend and backend testing and joint debugging;
7. Used Postman for API testing and JMeter for stress testing.
---
### Resource Permission Identification
- Permission identification for any entity class or single member variable using reflection and annotations.
```java
@Documented
@Retention(RetentionPolicy.RUNTIME)
@Target({ElementType.FIELD, ElementType.TYPE})
public @interface Auth {
    // Indicates the access permission of this field or class
    String auth();
    // Indicates fields to exclude when accessing the class
    String[] exclude() default {};
}
```
```java
/**
 * Add annotations on DTO to judge field access permissions, returns the class after fields are filtered.
 * Add annotations on the class to indicate the access permission of the class.
 * @param <T> Authentication DTO class
 * @author GLaDOS
 */
@Component
public class HasAuth <T> {

    /**
     * User permission
     */
    private String userAuth;

    /**
     * DTO entity
     */
    private T entity;

    /**
     * DTO class
     */
    private Class<T> clazz;

    public HasAuth() {}

    public HasAuth(String userAuth, T entity, Class<T> clazz) {
        this.userAuth = userAuth;
        this.entity = entity;
        this.clazz = clazz;
    }

    public T afterAuth(){
        return this.afterAuth(userAuth, entity, clazz);
    }

    public T afterAuth(String userAuth, T entity, Class<T> clazz){
        try{
            T instance = clazz.getDeclaredConstructor().newInstance();
            String superAuth = null;
            String[] exclude = {};
            Auth superAnnotation;
            if ((superAnnotation = entity.getClass().getAnnotation(Auth.class)) != null){
                // If declared on the class
                superAuth = superAnnotation.auth();
                exclude = superAnnotation.exclude();
            }
            for (Field df : entity.getClass().getDeclaredFields()) {
                df.setAccessible(true);
                Auth annotation = df.getAnnotation(Auth.class);
                Field newDf = instance.getClass().getDeclaredField(df.getName());
                newDf.setAccessible(true);
                if (annotation == null) newDf.set(instance, df.get(entity));
                else if (userAuth.contains(annotation.auth()) ||
                        superAuth != null && userAuth.contains(superAuth) &&
                                !isContains(df.getName(), exclude))
                    newDf.set(instance, df.get(entity));
            }
            return instance;
        }catch (Exception e){
            e.printStackTrace();
            throw new PMSException("Error reading field permissions", Error.UNKNOWN_FAILED);
        }
    }

    private boolean isContains(String s, String[] arr) {
        return Arrays.asList(arr).contains(s);
    }
}
```
- Encapsulated MinIO file upload.
```java
/**
 * File upload utility class
 * @author GLaDOS
 * @date 2023/4/1 18:22
 */
@Slf4j
@Component
public class UploadFiles {

    /**
     * Get mimeType by extension
     * @param ex file suffix
     * @return file type
     */
    private static String getMimeType(String ex){
        if (ex == null) ex = "";
        ContentInfo extensionMatch = ContentInfoUtil.findExtensionMatch(ex);
        if (extensionMatch != null)
            return extensionMatch.getMimeType();
        // Return generic octet-stream if empty
        return MediaType.APPLICATION_OCTET_STREAM_VALUE;
    }

    /**
     * Get file MD5
     * @param file file
     * @return md5
     */
    private static String getFileMd5(File file){
        try {
            FileInputStream fis = new FileInputStream(file);
            return DigestUtil.md5Hex(fis);
        } catch (FileNotFoundException e) {
            e.printStackTrace();
            log.error("Failed to convert filename to md5-------->"+e.getMessage());
            return null;
        }
    }

    /**
     * Upload file to MinIO
     * @param filename filename
     * @param localFilePath local path
     * @param bucket bucket
     * @param minioClient minio client
     * @return objectName
     */
    public String uploadFile2Minio(String filename, String localFilePath, String bucket, MinioClient minioClient){
        // Get suffix
        String ex = filename.substring(filename.lastIndexOf("."));
        // Get mimeType
        String mimeType = UploadFiles.getMimeType(ex);
        // Get file MD5
        String fileMd5 = UploadFiles.getFileMd5(new File(localFilePath));
        // Storage path in MinIO
        String objectName = DateUtil.format(new Date(), "yyyy/MM/dd") + "/" + fileMd5 + ex;

        // Upload file to MinIO
        try{
            minioClient.uploadObject(
                    UploadObjectArgs.builder()
                            .bucket(bucket)
                            .object(objectName)
                            .filename(localFilePath)
                            .contentType(mimeType)
                            .build()
            );
            return objectName;
        }catch (Exception e){
            e.printStackTrace();
            throw new PMSException("Upload failed!", Error.UPLOAD_FILE_FAILED);
        }
    }

    /**
     * Upload user avatar
     * @param filename filename
     * @param localFilePath file path
     * @param mapper mapper object corresponding to the user
     * @param bucket bucket
     * @param instance user class instance from database
     * @param <T> mapper
     * @param <K> user class
     * @return RR
     */
    public <T extends BaseMapper<K>, K> RestResponse<?> uploadFile(String filename,
                                                                   String localFilePath,
                                                                   T mapper,
                                                                   String bucket,
                                                                   K instance,
                                                                   MinioClient minioClient){
        if (instance == null)
            return RestResponse.validFail("No object!", Error.UNAUTHORIZED);
        UploadFiles uploadFiles = new UploadFiles();

        try {
            Field profile = instance.getClass().getDeclaredField("profile");
            profile.setAccessible(true);
            // First check if user already has an avatar
            String path;
            if ((path = (String) profile.get(instance)) != null){
                // Delete current avatar first
                minioClient.removeObject(
                        RemoveObjectArgs.builder()
                                .bucket(bucket)
                                .object(path)
                                .build()
                );
            }

            // Upload avatar
            String objectName = uploadFiles.uploadFile2Minio(filename, localFilePath, bucket, minioClient);

            // Upload file path to DB
            profile.set(instance, objectName);
            if (mapper.updateById(instance) == 1)
                return RestResponse.success("success", objectName, Valid.UPLOAD_FILE_SUCCESS);
            return RestResponse.validFail("Upload failed!", Error.UPLOAD_FILE_FAILED);
        }catch (Exception e){
            e.printStackTrace();
            throw new PMSException("Upload failed!", Error.UPLOAD_FILE_FAILED);
        }
    }
}
```
- Convert the `profile` field and the table storing image info IDs into the actual image URLs.
```java
/**
 * @author GLaDOS
 * @date 2023/4/5 18:05
 */
public class General {

    /**
     * Convert profile and image info ID tables into actual image addresses
     * @param dClazz dto.class
     * @param listDto Array(dto)
     * @param <O> po
     * @param <D> dto
     */
    public <O, D> void fillPictInfo(Class<? extends D> dClazz,
                                       List<D> listDto, Page<O> page,
                                       PictMapper pictMapper){
        try{
            // Iterate through paginated information
            for (O record : page.getRecords()) {
                // Instantiate a dto
                D result = dClazz.getDeclaredConstructor().newInstance();
                // Get objectName variable of result
                Field objectName = result.getClass().getDeclaredField("objectName");
                objectName.setAccessible(true);
                // Copy single paginated info to dto
                BeanUtil.copyProperties(record, result);
                // Get profile variable and id variable of paginated info
                Field profile = record.getClass().getDeclaredField("profile");
                Field id = Arrays.stream(record.getClass().getDeclaredFields()).filter(field -> field.getName().contains("id")).findFirst().orElse(null);
                if (id != null)
                    id.setAccessible(true);
                profile.setAccessible(true);
                String profiles = (String) profile.get(record);
                if (profiles != null){
                    ArrayList<String> names = new ArrayList<>();
                    for (String s : profiles.split(",")) {
                        // Get corresponding pict info
                        Pict pict = pictMapper.selectById(s);
                        // Write image info into result
                        names.add(pict.getObjectName());
                        // Set ProfileId for image info
                        if (pict.getProfileId() == null && id != null){
                            pict.setProfileId((Integer) id.get(record));
                        }
                        pictMapper.updateById(pict);
                    }
                    objectName.set(result, names);
                }
                listDto.add(result);
            }
        }catch (Exception e){
            e.printStackTrace();
            throw new PMSException("Unable to retrieve corresponding pict info");
        }
    }
}
```
- Query building information table with a tree structure.
**SQL Statement**
```mysql
with recursive t1 as (
    select p.* from house p where p.hid = #{id}
    union all
    select p1.* from house p1 inner join t1 on t1.hid = p1.parent
)
select * from t1 order by t1.parent
```
**Java Statement**
```java
/**
 * <p>
 *  Service implementation class
 * </p>
 *
 * @author GLaDOS
 */
@Slf4j
@Service
public class HouseServiceImpl extends ServiceImpl<HouseMapper, House> implements HouseService {

    @Autowired
    private HouseMapper houseMapper;

    @Override
    public RestResponse<ResultHouseDto> getBuildingInfoById(Integer id, String type) {
        Integer parent = 0;
        Map<Integer, List<ResultHouseDto>> houseDtoHashMap = new LinkedHashMap<>();
        ArrayList<ResultHouseDto> resultHouseDto = new ArrayList<>();
        List<House> houseInfoByOrder = houseMapper.getHouseInfoByOrder(id);

        if (houseInfoByOrder == null)
            return RestResponse.validFail("No object", Error.DATABASE_SELECT_FAILED);
        try {
            for (House house : houseInfoByOrder) {
                // Iterate through all objects
                if (!house.getParent().equals(parent)) {
                    // When the parent node of an object does not equal parent, save resultHouseDto in map and create new reference
                    houseDtoHashMap.put(parent, resultHouseDto);
                    resultHouseDto = new ArrayList<>();
                    parent = house.getParent();
                }
                ResultHouseDto temp = new ResultHouseDto();
                BeanUtil.copyProperties(house, temp);
                temp.setToDisLabel(temp.getValue() + temp.getLabel());
                resultHouseDto.add(temp);
            }
            if (resultHouseDto.size() > 0)
                houseDtoHashMap.put(parent, resultHouseDto);

            List<Integer> collect = new ArrayList<>(houseDtoHashMap.keySet());
            Collections.reverse(collect);

            // Bubble-sort like logic
            for (int i = 0; i < collect.size(); i++) {
                for (int j = i + 1; j < collect.size(); j++) {
                    for (ResultHouseDto houseDto : houseDtoHashMap.get(collect.get(j))) {
                        if (collect.get(i).equals(houseDto.getHid())) {
                            houseDto.setChildren(houseDtoHashMap.get(collect.get(i)));
                            break;
                        }
                    }
                }
            }

            ResultHouseDto finalResult = houseDtoHashMap.get(0).get(0);
            finalResult.setLastId(houseMapper.getHouseLastId());
            return RestResponse.success(finalResult, "Query successful", Valid.DATABASE_SELECT_SUCCESS);
        } catch (Exception e) {
            e.printStackTrace();
            throw new PMSException("Failed to retrieve building information", Error.DATABASE_SELECT_FAILED);
        }
    }
}
```
---
## System Page Showcase
### Main Page
![Main Page](./img/主页面.png)
### Login Page
![Login Page](./img/登录页面.png)
### Personal Center
![Personal Center](./img/个人中心.png)
### Complaint Page
![Complaint Page](./img/投诉页面.png)
### Complaint Feedback
![Complaint Feedback](./img/投诉反馈.png)
