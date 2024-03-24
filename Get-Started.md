# Get Started
การตรวจสอบความถูกต้องของฟอร์มอย่างง่ายดายด้วย React Hook Form

## การติดตั้ง   
การติดตั้ง React Hook Form เพียงแค่ใช้คำสั่งเดียวและคุณก็พร้อมที่จะเริ่มต้น   
```
npm install react-hook-form
```
## ตัวอย่าง   
ตัวอย่างโค้ดต่อไปนี้แสดงการใช้งานพื้นฐาน:
```ts
import { useForm, SubmitHandler } from "react-hook-form"

type Inputs = {
  example: string
  exampleRequired: string
}

export default function App() {
  const {
    register,
    handleSubmit,
    watch,
    formState: { errors },
  } = useForm<Inputs>()
  const onSubmit: SubmitHandler<Inputs> = (data) => console.log(data)

  console.log(watch("example")) // ติดตามค่าอินพุตโดยการส่งชื่อของมัน

  return (
    /* "handleSubmit" จะตรวจสอบความถูกต้องของอินพุตของคุณก่อนที่จะเรียกใช้ "onSubmit" */
    <form onSubmit={handleSubmit(onSubmit)}>
      {/* ลงทะเบียนอินพุตของคุณเข้ากับ hook โดยการเรียกใช้ฟังก์ชัน "register" */}
      <input defaultValue="test" {...register("example")} />

      {/* รวมการตรวจสอบความถูกต้องพร้อมกับ required หรือกฎการตรวจสอบความถูกต้องตามมาตรฐาน HTML อื่นๆ */}
      <input {...register("exampleRequired", { required: true })} />
      {/* errors จะถูกคืนกลับเมื่อการตรวจสอบความถูกต้องของฟิลด์ล้มเหลว */}
      {errors.exampleRequired && <span>This field is required</span>}

      <input type="submit" />
    </form>
  )
}
```
# React Web Video Tutorial
บทเรียนวิดีโอนี้แสดงการใช้งานพื้นฐานและแนวคิดของ React Hook Form
[![React Hook Form - Get Started](https://github.com/pok9/react-hook-form-overview/assets/47868032/1f3f62c8-5cea-4252-bbda-15c6141c1350)](https://www.youtube.com/watch?v=RkXv4AXXC_4)

# Register fields
หนึ่งในแนวคิดหลักใน React Hook Form คือการลงทะเบียนคอมโพเนนต์ของคุณเข้ากับ hook นี้จะทำให้ค่าของมันสามารถใช้ได้ทั้งในการตรวจสอบความถูกต้องของฟอร์มและการส่งข้อมูล

หมายเหตุ: แต่ละฟิลด์จำเป็นต้องมีชื่อเป็นคีย์สำหรับกระบวนการลงทะเบียน

```ts
import ReactDOM from "react-dom"
import { useForm, SubmitHandler } from "react-hook-form"


enum GenderEnum {
  female = "female",
  male = "male",
  other = "other",
}


interface IFormInput {
  firstName: string
  gender: GenderEnum
}


export default function App() {
  const { register, handleSubmit } = useForm<IFormInput>()
  const onSubmit: SubmitHandler<IFormInput> = (data) => console.log(data)


  return (
    <form onSubmit={handleSubmit(onSubmit)}>
      <label>First Name</label>
      <input {...register("firstName")} />
      <label>Gender Selection</label>
      <select {...register("gender")}>
        <option value="female">female</option>
        <option value="male">male</option>
        <option value="other">other</option>
      </select>
      <input type="submit" />
    </form>
  )
}
```
# Apply validation
React Hook Form ทำให้การตรวจสอบความถูกต้องของฟอร์มเป็นเรื่องง่ายโดยการปรับให้เข้ากับมาตรฐาน HTML ที่มีอยู่สำหรับการตรวจสอบความถูกต้องของฟอร์ม

รายการของกฎการตรวจสอบความถูกต้องที่รองรับ:

* จำเป็น (required)
* ขั้นต่ำ (min)
* สูงสุด (max)
* ความยาวขั้นต่ำ (minLength)
* ความยาวสูงสุด (maxLength)
* รูปแบบ (pattern)
* ตรวจสอบ (validate)

คุณสามารถอ่านรายละเอียดเพิ่มเติมเกี่ยวกับแต่ละกฎในส่วนการลงทะเบียน


```ts
import { useForm, SubmitHandler } from "react-hook-form"


interface IFormInput {
  firstName: string
  lastName: string
  age: number
}


export default function App() {
  const { register, handleSubmit } = useForm<IFormInput>()
  const onSubmit: SubmitHandler<IFormInput> = (data) => console.log(data)


  return (
    <form onSubmit={handleSubmit(onSubmit)}>
      <input {...register("firstName", { required: true, maxLength: 20 })} />
      <input {...register("lastName", { pattern: /^[A-Za-z]+$/i })} />
      <input type="number" {...register("age", { min: 18, max: 99 })} />
      <input type="submit" />
    </form>
  )
}
```
# Integrating an existing form
การรวมฟอร์มที่มีอยู่ให้เป็นเรื่องง่าย ขั้นตอนสำคัญคือการลงทะเบียน ref ของคอมโพเนนต์และกำหนด props ที่เกี่ยวข้องให้กับอินพุตของคุณ

```ts
import { Path, useForm, UseFormRegister, SubmitHandler } from "react-hook-form"


interface IFormValues {
  "First Name": string
  Age: number
}


type InputProps = {
  label: Path<IFormValues>
  register: UseFormRegister<IFormValues>
  required: boolean
}


// คอมโพเนนต์ต่อไปนี้เป็นตัวอย่างของคอมโพเนนต์อินพุตที่มีอยู่ของคุณ
const Input = ({ label, register, required }: InputProps) => (
  <>
    <label>{label}</label>
    <input {...register(label, { required })} />
  </>
)


// คุณสามารถใช้ React.forwardRef เพื่อส่ง ref ไปด้วย
const Select = React.forwardRef<
  HTMLSelectElement,
  { label: string } & ReturnType<UseFormRegister<IFormValues>>
>(({ onChange, onBlur, name, label }, ref) => (
  <>
    <label>{label}</label>
    <select name={name} ref={ref} onChange={onChange} onBlur={onBlur}>
      <option value="20">20</option>
      <option value="30">30</option>
    </select>
  </>
))


const App = () => {
  const { register, handleSubmit } = useForm<IFormValues>()


  const onSubmit: SubmitHandler<IFormValues> = (data) => {
    alert(JSON.stringify(data))
  }


  return (
    <form onSubmit={handleSubmit(onSubmit)}>
      <Input label="First Name" register={register} required />
      <Select label="Age" {...register("Age")} />
      <input type="submit" />
    </form>
  )
}
```
# Integrating with UI libraries
React Hook Form ทำให้การรวมกับไลบรารีคอมโพเนนต์ UI ภายนอกเป็นเรื่องง่าย หากคอมโพเนนต์ไม่เปิดเผย ref ของอินพุต คุณควรใช้คอมโพเนนต์ Controller ซึ่งจะดูแลกระบวนการลงทะเบียนให้

```ts
import Select from "react-select"
import { useForm, Controller, SubmitHandler } from "react-hook-form"
import { Input } from "@material-ui/core"


interface IFormInput {
  firstName: string
  lastName: string
  iceCreamType: { label: string; value: string }
}


const App = () => {
  const { control, handleSubmit } = useForm({
    defaultValues: {
      firstName: "",
      lastName: "",
      iceCreamType: {},
    },
  })


  const onSubmit: SubmitHandler<IFormInput> = (data) => {
    console.log(data)
  }


  return (
    <form onSubmit={handleSubmit(onSubmit)}>
      <Controller
        name="firstName"
        control={control}
        render={({ field }) => <Input {...field} />}
      />
      <Controller
        name="iceCreamType"
        control={control}
        render={({ field }) => (
          <Select
            {...field}
            options={[
              { value: "chocolate", label: "Chocolate" },
              { value: "strawberry", label: "Strawberry" },
              { value: "vanilla", label: "Vanilla" },
            ]}
          />
        )}
      />
      <input type="submit" />
    </form>
  )
}
```
# Integrating Controlled Inputs
ไลบรารีนี้สนับสนุนการใช้งานคอมโพเนนต์ที่ไม่ควบคุม (uncontrolled components) และอินพุต HTML แบบดั้งเดิม อย่างไรก็ตาม การทำงานร่วมกับคอมโพเนนต์ controlled ภายนอก เช่น React-Select, AntD และ MUI นั้นอาจเป็นเรื่องยาก ในการทำให้เรื่องนี้เป็นเรื่องง่าย เรามีคอมโพเนนต์ wrapper ที่ชื่อว่า Controller, เพื่อทำให้กระบวนการรวมเข้าด้วยกันง่ายขึ้น พร้อมทั้งยังให้คุณมีอิสระในการใช้งาน custom register

การใช้งาน Component API
```ts
import { useForm, Controller, SubmitHandler } from "react-hook-form"
import { TextField, Checkbox } from "@material-ui/core"


interface IFormInputs {
  TextField: string
  MyCheckbox: boolean
}


function App() {
  const { handleSubmit, control, reset } = useForm<IFormInputs>({
    defaultValues: {
      MyCheckbox: false,
    },
  })
  const onSubmit: SubmitHandler<IFormInputs> = (data) => console.log(data)


  return (
    <form onSubmit={handleSubmit(onSubmit)}>
      <Controller
        name="MyCheckbox"
        control={control}
        rules={{ required: true }}
        render={({ field }) => <Checkbox {...field} />}
      />
      <input type="submit" />
    </form>
  )
}
```
การใช้งาน Hooks API
```ts
import * as React from "react"
import { useForm, useController, UseControllerProps } from "react-hook-form"


type FormValues = {
  FirstName: string
}


function Input(props: UseControllerProps<FormValues>) {
  const { field, fieldState } = useController(props)


  return (
    <div>
      <input {...field} placeholder={props.name} />
      <p>{fieldState.isTouched && "Touched"}</p>
      <p>{fieldState.isDirty && "Dirty"}</p>
      <p>{fieldState.invalid ? "invalid" : "valid"}</p>
    </div>
  )
}


export default function App() {
  const { handleSubmit, control } = useForm<FormValues>({
    defaultValues: {
      FirstName: "",
    },
    mode: "onChange",
  })
  const onSubmit = (data: FormValues) => console.log(data)


  return (
    <form onSubmit={handleSubmit(onSubmit)}>
      <Input control={control} name="FirstName" rules={{ required: true }} />
      <input type="submit" />
    </form>
  )
}
```

# Integrating with global state
ไลบรารีนี้ไม่ต้องการให้คุณพึ่งพาไลบรารีการจัดการสถานะ, แต่คุณสามารถรวมมันเข้ากับไลบรารีเหล่านั้นได้อย่างง่ายดาย
```ts
import { useForm } from "react-hook-form"
import { connect } from "react-redux"
import updateAction from "./actions"


export default function App(props) {
  const { register, handleSubmit, setValue } = useForm({
    defaultValues: {
      firstName: "",
      lastName: "",
    },
  })
  // ส่งข้อมูลของคุณเข้าไปใน Redux store
  const onSubmit = (data) => props.updateAction(data)


  return (
    <form onSubmit={handleSubmit(onSubmit)}>
      <input {...register("firstName")} />
      <input {...register("lastName")} />
      <input type="submit" />
    </form>
  )
}


// เชื่อมต่อคอมโพเนนต์ของคุณกับ redux
connect(
  ({ firstName, lastName }) => ({ firstName, lastName }),
  updateAction
)(YourForm)
```
# Integrating with services
เพื่อรวม React Hook Form กับบริการต่างๆ คุณสามารถใช้การจัดการการส่งข้อมูลที่มีให้ในไลบรารีนี้ได้ คอมโพเนนต์ <Form /> ช่วยให้คุณส่งข้อมูลฟอร์มไปยัง API endpoint หรือบริการอื่นๆ ได้อย่างง่ายดาย ค้นหาเพิ่มเติมเกี่ยวกับคอมโพเนนต์ Form
```ts
import { Form } from "react-hook-form"

function App() {
  const { register, control } = useForm()

  return (
    <Form
      action="/api/save" // ส่งคำขอ post พร้อมกับ FormData
      // encType={'application/json'} คุณยังสามารถเปลี่ยนไปใช้ object json
      onSuccess={() => {
        alert("Your application is updated.")
      }}
      onError={() => {
        alert("Submission has failed.")
      }}
      control={control}
    >
      <input {...register("firstName", { required: true })} />
      <input {...register("lastName", { required: true })} />
      <button>Submit</button>
    </Form>
  )
}
```
# Handle errors
React Hook Form มีอ็อบเจกต์ errors ให้เพื่อแสดงข้อผิดพลาดในฟอร์ม ประเภทของ errors จะแสดงผลตามข้อจำกัดของการตรวจสอบความถูกต้องที่กำหนดไว้ ตัวอย่างต่อไปนี้แสดงกฎการตรวจสอบความถูกต้องที่จำเป็น
```ts
import { useForm } from "react-hook-form"


export default function App() {
  const {
    register,
    formState: { errors },
    handleSubmit,
  } = useForm()
  const onSubmit = (data) => console.log(data)


  return (
    <form onSubmit={handleSubmit(onSubmit)}>
      <input
        {...register("firstName", { required: true })}
        aria-invalid={errors.firstName ? "true" : "false"}
      />
      {errors.firstName?.type === "required" && (
        <p role="alert">First name is required</p>
      )}


      <input
        {...register("mail", { required: "Email Address is required" })}
        aria-invalid={errors.mail ? "true" : "false"}
      />
      {errors.mail && <p role="alert">{errors.mail.message}</p>}


      <input type="submit" />
    </form>
  )
}
```

# Schema Validation
เรายังรองรับการตรวจสอบความถูกต้องของฟอร์มตามสคีมาด้วย Yup, Zod, Superstruct และ Joi ที่คุณสามารถส่งสคีมาของคุณไปยัง useForm ในฐานะการตั้งค่าเพิ่มเติมได้ มันจะตรวจสอบข้อมูลอินพุตของคุณกับสคีมาและจะคืนค่ามาเป็นข้อผิดพลาดหรือผลลัพธ์ที่ถูกต้อง

ขั้นตอนที่ 1: ติดตั้ง Yup เข้ากับโปรเจกต์ของคุณ
```
npm install @hookform/resolvers yup
```

ขั้นตอนที่ 2: เตรียมสคีมาสำหรับการตรวจสอบความถูกต้องและลงทะเบียนอินพุตด้วย React Hook Form
```ts
import { useForm } from "react-hook-form"
import { yupResolver } from "@hookform/resolvers/yup"
import * as yup from "yup"


const schema = yup
  .object({
    firstName: yup.string().required(),
    age: yup.number().positive().integer().required(),
  })
  .required()


export default function App() {
  const {
    register,
    handleSubmit,
    formState: { errors },
  } = useForm({
    resolver: yupResolver(schema),
  })
  const onSubmit = (data) => console.log(data)


  return (
    <form onSubmit={handleSubmit(onSubmit)}>
      <input {...register("firstName")} />
      <p>{errors.firstName?.message}</p>


      <input {...register("age")} />
      <p>{errors.age?.message}</p>


      <input type="submit" />
    </form>
  )
}
```

# React Native
คุณจะได้รับการเพิ่มประสิทธิภาพและการปรับปรุงเช่นเดียวกันใน React Native เพื่อรวมกับคอมโพเนนต์อินพุต คุณสามารถห่อมันด้วย Controller
```ts
import { Text, View, TextInput, Button, Alert } from "react-native"
import { useForm, Controller } from "react-hook-form"


export default function App() {
  const {
    control,
    handleSubmit,
    formState: { errors },
  } = useForm({
    defaultValues: {
      firstName: "",
      lastName: "",
    },
  })
  const onSubmit = (data) => console.log(data)


  return (
    <View>
      <Controller
        control={control}
        rules={{
          required: true,
        }}
        render={({ field: { onChange, onBlur, value } }) => (
          <TextInput
            placeholder="First name"
            onBlur={onBlur}
            onChangeText={onChange}
            value={value}
          />
        )}
        name="firstName"
      />
      {errors.firstName && <Text>This is required.</Text>}


      <Controller
        control={control}
        rules={{
          maxLength: 100,
        }}
        render={({ field: { onChange, onBlur, value } }) => (
          <TextInput
            placeholder="Last name"
            onBlur={onBlur}
            onChangeText={onChange}
            value={value}
          />
        )}
        name="lastName"
      />


      <Button title="Submit" onPress={handleSubmit(onSubmit)} />
    </View>
  )
}
```
# TypeScript
React Hook Form ถูกสร้างด้วย TypeScript และคุณสามารถกำหนดประเภทข้อมูล FormData เพื่อสนับสนุนค่าฟอร์ม
```ts
import * as React from "react"
import { useForm } from "react-hook-form"


type FormData = {
  firstName: string
  lastName: string
}


export default function App() {
  const {
    register,
    setValue,
    handleSubmit,
    formState: { errors },
  } = useForm<FormData>()
  const onSubmit = handleSubmit((data) => console.log(data))
  // firstName และ lastName จะมีประเภทที่ถูกต้อง


  return (
    <form onSubmit={onSubmit}>
      <label>First Name</label>
      <input {...register("firstName")} />
      <label>Last Name</label>
      <input {...register("lastName")} />
      <button
        type="button"
        onClick={() => {
          setValue("lastName", "luo") // ✅
          setValue("firstName", true) // ❌: true ไม่ใช่สตริง
          errors.bill // ❌: ไม่มีคุณสมบัติ bill
        }}
      >
        SetValue
      </button>
    </form>
  )
}
```
# Design and philosophy
การออกแบบและปรัชญาของ React Hook Form มุ่งเน้นไปที่ประสบการณ์ของผู้ใช้และนักพัฒนา ไลบรารีมีเป้าหมายเพื่อให้ผู้ใช้มีประสบการณ์การโต้ตอบที่ราบรื่นยิ่งขึ้นโดยการปรับแต่งประสิทธิภาพและปรับปรุงการเข้าถึง บางส่วนของการปรับปรุงประสิทธิภาพรวมถึง:

* การแนะนำโมเดลการสมัครรับข้อมูลสถานะของฟอร์มผ่าน proxy
* การหลีกเลี่ยงการคำนวณที่ไม่จำเป็น
* การแยกการเรนเดอร์คอมโพเนนต์ใหม่เมื่อจำเป็น

โดยรวมแล้ว มันช่วยปรับปรุงประสบการณ์ผู้ใช้ในขณะที่ผู้ใช้โต้ตอบกับแอปพลิเคชัน สำหรับนักพัฒนา เรานำเสนอการตรวจสอบความถูกต้องที่ฝังอยู่ในตัวและปรับให้เข้ากับมาตรฐาน HTML อย่างใกล้ชิด ช่วยให้สามารถขยายได้เพิ่มเติมด้วยวิธีการตรวจสอบความถูกต้องที่มีประสิทธิภาพและการรวมกับการตรวจสอบความถูกต้องตามสคีมาโดยธรรมชาติ นอกจากนี้ การมีฟอร์มที่ตรวจสอบประเภทอย่างแข็งแกร่งด้วยความช่วยเหลือจาก typescript ให้ข้อเสนอแนะในช่วงเวลาก่อนการสร้างเพื่อช่วยและแนะนำนักพัฒนาในการสร้างโซลูชันฟอร์มที่แข็งแกร่ง

การบรรยายต่อไปนี้โดย Bill ได้แสดงบางส่วนของไอเดียและรูปแบบการออกแบบ:

[![React Europe conference 2021: Enhances forms with developer experience and user experience](https://github.com/pok9/react-hook-form-overview/assets/47868032/f9812696-d453-4033-92ca-f7d39073e2be)](https://www.youtube.com/watch?v=ZFxHdpzaEmM)


