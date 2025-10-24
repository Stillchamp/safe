<template>
  <div>
   
    <!-- Modal Overlay -->
    <div v-if="show" :style="styles.overlay" @click="closeModal">
      <!-- Modal Container -->
      <div :style="styles.modal" @click.stop>
        <!-- Close Button -->
        <button @click="closeModal" :style="styles.closeBtn">✕</button>

        <!-- Modal Content -->
        <div :style="styles.content">
          <h1 :style="styles.title">Welcome to SafeKey.</h1>
          <p :style="styles.subtitle">Access your decentralized vault securely.</p>

          <!-- Connect Wallet Button -->
          <button :style="styles.walletBtn">
            <span style="margin-right: 8px;">💳</span> Connect Wallet
          </button>
          <p :style="styles.walletSubtext">Supports Sui, Bitcoin, Metamask and More.</p>

          <!-- Divider -->
          <div :style="styles.divider">
            <span :style="styles.dividerText">or</span>
          </div>

          <!-- Email Section -->
          <h3 :style="styles.emailTitle">Continue with Email</h3>
          <input
            v-model="email"
            type="email"
            placeholder="Email"
            :style="styles.emailInput"
          />

          <!-- Continue Button -->
          <button @click="handleContinue" :style="styles.continueBtn">
            Continue
          </button>
          <p :style="styles.continueSubtext">We'll send you a one-time verification code.</p>

          <!-- Checkbox & Sign Up -->
          <div :style="styles.checkboxContainer">
            <input
              v-model="agreedToTerms"
              type="checkbox"
              :style="styles.checkbox"
            />
            <label :style="styles.checkboxLabel">
              By continuing, you agree to our Terms & Privacy Policy.
            </label>
          </div>

          <!-- Sign Up Button -->
          <button @click="handleSignUp" :style="styles.signupBtn">
            Sign Up
          </button>
        </div>
      </div>
    </div>
  </div>
</template>

<script setup lang="ts">
import { ref, type CSSProperties } from 'vue'

const props = defineProps({
  show: { type: Boolean, required: true }
})
const emit = defineEmits(['close'])

const email = ref('')
const agreedToTerms = ref(false)

const closeModal = () => {
  emit('close')
  email.value = ''
  agreedToTerms.value = false
}

const handleContinue = () => {
  if (email.value) {
    alert(`Verification code sent to ${email.value}`)
  } else {
    alert('Please enter your email')
  }
}

const handleSignUp = () => {
  if (!agreedToTerms.value) {
    alert('Please agree to the Terms & Privacy Policy')
    return
  }
  if (email.value) {
    alert(`Sign up initiated for ${email.value}`)
    closeModal()
  } else {
    alert('Please enter your email')
  }
}

const styles: Record<string, CSSProperties> = {
  triggerLink: {
    padding: '12px 32px',
    backgroundColor: '#a3e635',
    color: '#000000',
    fontWeight: '600',
    border: 'none',
    borderRadius: '8px',
    cursor: 'pointer',
    fontSize: '16px',
    transition: 'background-color 0.3s',
    textDecoration: 'none',
    display: 'inline-block',
  },
  overlay: {
    position: 'fixed',
    top: '0',
    left: '0',
    right: '0',
    bottom: '0',
    backgroundColor: 'rgba(0, 0, 0, 0.7)',
    display: 'flex',
    alignItems: 'center',
    justifyContent: 'center',
    zIndex: '1000',
  },
  modal: {
    backgroundColor: '#000000',
    borderRadius: '16px',
    border: '1px solid #333333',
    maxWidth: '600px',
    width: '90%',
    maxHeight: '90vh',
    overflowY: 'auto',
    position: 'relative',
    boxShadow: '0 20px 60px rgba(0, 0, 0, 0.5)',
  },
  closeBtn: {
    position: 'absolute',
    top: '16px',
    right: '16px',
    backgroundColor: 'transparent',
    border: 'none',
    color: '#9ca3af',
    fontSize: '24px',
    cursor: 'pointer',
    width: '32px',
    height: '32px',
    display: 'flex',
    alignItems: 'center',
    justifyContent: 'center',
    transition: 'color 0.3s',
  },
  content: {
    padding: '60px 40px 40px 40px',
    textAlign: 'center',
    color: '#ffffff',
  },
  title: {
    fontSize: '32px',
    fontWeight: 'bold',
    marginBottom: '12px',
    color: '#ffffff',
  },
  subtitle: {
    color: '#9ca3af',
    fontSize: '16px',
    marginBottom: '32px',
  },
  walletBtn: {
    width: '100%',
    padding: '14px',
    backgroundColor: '#a3e635',
    color: '#000000',
    fontWeight: '600',
    border: 'none',
    borderRadius: '8px',
    cursor: 'pointer',
    fontSize: '16px',
    marginBottom: '8px',
    transition: 'background-color 0.3s',
    display: 'flex',
    alignItems: 'center',
    justifyContent: 'center',
  },
  walletSubtext: {
    color: '#6b7280',
    fontSize: '14px',
    marginBottom: '24px',
  },
  divider: {
    display: 'flex',
    alignItems: 'center',
    margin: '32px 0',
    position: 'relative',
  },
  dividerText: {
    backgroundColor: '#000000',
    color: '#6b7280',
    padding: '0 12px',
    fontSize: '14px',
    position: 'relative',
    zIndex: '1',
  },
  emailTitle: {
    fontSize: '18px',
    fontWeight: '600',
    marginBottom: '16px',
    color: '#ffffff',
  },
  emailInput: {
    width: '100%',
    padding: '12px 16px',
    backgroundColor: 'transparent',
    border: '1px solid #444444',
    borderRadius: '8px',
    color: '#ffffff',
    fontSize: '16px',
    marginBottom: '16px',
    boxSizing: 'border-box',
    fontFamily: 'inherit',
  },
  continueBtn: {
    width: '100%',
    padding: '14px',
    backgroundColor: '#a3e635',
    color: '#000000',
    fontWeight: '600',
    border: 'none',
    borderRadius: '8px',
    cursor: 'pointer',
    fontSize: '16px',
    marginBottom: '8px',
    transition: 'background-color 0.3s',
  },
  continueSubtext: {
    color: '#6b7280',
    fontSize: '12px',
    marginBottom: '24px',
  },
  checkboxContainer: {
    display: 'flex',
    alignItems: 'center',
    gap: '12px',
    marginBottom: '20px',
    justifyContent: 'center',
  },
  checkbox: {
    width: '18px',
    height: '18px',
    cursor: 'pointer',
    accentColor: '#a3e635',
  },
  checkboxLabel: {
    color: '#9ca3af',
    fontSize: '14px',
    cursor: 'pointer',
  },
  signupBtn: {
    width: '100%',
    padding: '14px',
    backgroundColor: '#a3e635',
    color: '#000000',
    fontWeight: '600',
    border: 'none',
    borderRadius: '8px',
    cursor: 'pointer',
    fontSize: '16px',
    transition: 'background-color 0.3s',
  },
}
</script>