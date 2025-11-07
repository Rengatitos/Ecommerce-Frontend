<template>
  <div class="register-container">
    <div class="background">
      <div class="shape"></div>
      <div class="shape"></div>
    </div>

    <form id="RegisterForm" @submit.prevent="register">
      <h3>Register Here</h3>

      <div class="form-grid">
        <div class="form-column">
          <label for="firstName">First name</label>
          <input type="text" placeholder="First name" id="firstName" v-model="firstName" />

          <label for="lastName">Last name</label>
          <input type="text" placeholder="Last name" id="lastName" v-model="lastName" />

          <label for="dateOfBirth">Date of birth</label>
          <input type="date" id="dateOfBirth" v-model="dateOfBirth" />

          <label for="country">Country (ISO)</label>
          <input type="text" placeholder="PE" id="country" v-model="country" />
        </div>

        <div class="form-column">
          <label for="address">Address</label>
          <input type="text" placeholder="Address" id="address" v-model="address" />

          <label for="email">Email</label>
          <input type="text" placeholder="Email" id="email" v-model="email" />

          <label for="password">Password</label>
          <input type="password" placeholder="Password" id="password" v-model="password" />

          <label for="confirmPassword">Confirm Password</label>
          <input
            type="password"
            placeholder="Confirm Password"
            id="confirmPassword"
            v-model="confirmPassword"
          />
        </div>
      </div>

      <label for="type">Type</label>
      <input type="text" placeholder="U" id="type" v-model="type" />

      <div class="buttons">
        <button type="submit">Registrar</button>
        <button type="button" @click="goToLogin">Iniciar sesión</button>
      </div>

      <div class="social">
        <div class="go"><i class="fab fa-google"></i> Google</div>
        <div class="fb"><i class="fab fa-facebook"></i> Facebook</div>
      </div>
    </form>
  </div>
</template>

<script>
export default {
  name: 'RegisterForm',
  data() {
    return {
      firstName: '',
      lastName: '',
      dateOfBirth: '',
      country: '',
      address: '',
      email: '',
      password: '',
      confirmPassword: '',
      type: 'U',
    }
  },
  methods: {
    async register() {
      if (this.password !== this.confirmPassword) {
        alert('Las contraseñas no coinciden')
        return
      }

      const payload = {
        firstName: this.firstName,
        lastName: this.lastName,
        dateOfBirth: this.dateOfBirth,
        country: this.country,
        address: this.address,
        email: this.email,
        password: this.password,
        type: this.type || 'U',
      }

      try {
        const res = await this.$axios.post('http://localhost:5231/api/user/signup', payload, {
          headers: { 'Content-Type': 'application/json' },
        })
        console.log('Registro aceptado', res.data)
      } catch (err) {
        console.error('Error en registro:', err.response ? err.response.data : err.message)
      }
    },
    goToLogin() {
      this.$router?.push('/login')
    },
  },
}
</script>

<style scoped>
/* ---------- CONTENEDOR GENERAL ---------- */
.register-container {
  min-height: 100vh;
  display: flex;
  flex-direction: column;
  justify-content: center;
  align-items: center;
  background-color: #080710;
  position: relative;
  overflow: hidden;
  padding: 40px 20px;
}

/* ---------- FORMULARIO ---------- */
form {
  width: 100%;
  max-width: 750px;
  background-color: rgba(255, 255, 255, 0.13);
  border-radius: 10px;
  backdrop-filter: blur(10px);
  border: 2px solid rgba(255, 255, 255, 0.1);
  box-shadow: 0 0 40px rgba(8, 7, 16, 0.6);
  padding: 40px 50px;
  color: #fff;
}

form * {
  font-family: 'Poppins', sans-serif;
  color: #ffffff;
  letter-spacing: 0.5px;
  outline: none;
  border: none;
}

form h3 {
  font-size: 32px;
  font-weight: 500;
  text-align: center;
  margin-bottom: 30px;
}

/* ---------- CUADRÍCULA DE DOS COLUMNAS ---------- */
.form-grid {
  display: grid;
  grid-template-columns: repeat(auto-fit, minmax(250px, 1fr));
  gap: 25px 40px;
}

label {
  display: block;
  margin-top: 15px;
  font-size: 16px;
  font-weight: 500;
}

input {
  display: block;
  height: 45px;
  width: 100%;
  background-color: rgba(255, 255, 255, 0.07);
  border-radius: 3px;
  padding: 0 10px;
  margin-top: 6px;
  font-size: 14px;
  font-weight: 300;
}

::placeholder {
  color: #e5e5e5;
}

/* ---------- BOTONES ---------- */
.buttons {
  display: flex;
  flex-wrap: wrap;
  gap: 15px;
  margin-top: 25px;
}
button {
  flex: 1;
  background-color: #ffffff;
  color: #080710;
  padding: 12px 0;
  font-size: 15px;
  font-weight: 600;
  border-radius: 5px;
  cursor: pointer;
}

/* ---------- REDES SOCIALES ---------- */
.social {
  margin-top: 30px;
  display: flex;
  justify-content: center;
  gap: 25px;
}
.social div {
  width: 150px;
  border-radius: 3px;
  padding: 8px;
  background-color: rgba(255, 255, 255, 0.27);
  color: #eaf0fb;
  text-align: center;
  cursor: pointer;
}
.social div:hover {
  background-color: rgba(255, 255, 255, 0.47);
}
.social i {
  margin-right: 4px;
}

/* ---------- FONDO DECORATIVO ---------- */
.background .shape {
  position: absolute;
  border-radius: 50%;
}
.shape:first-child {
  background: linear-gradient(#1845ad, #23a2f6);
  height: 200px;
  width: 200px;
  top: 5%;
  left: 10%;
}
.shape:last-child {
  background: linear-gradient(to right, #ff512f, #f09819);
  height: 250px;
  width: 250px;
  bottom: 5%;
  right: 10%;
}

/* ---------- RESPONSIVE ---------- */
@media (max-width: 700px) {
  form {
    padding: 30px 25px;
  }
  .form-grid {
    grid-template-columns: 1fr;
  }
  .social {
    flex-direction: column;
    align-items: center;
  }
  .social div {
    width: 100%;
  }
}
</style>
