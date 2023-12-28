<script setup lang="ts">
import { createWeb3Modal, defaultConfig, useWeb3Modal } from '@web3modal/ethers/vue'
import { BrowserProvider, Contract, formatUnits, type Eip1193Provider } from 'ethers';
import { ERC20_ABI } from '@/contract/abi';
import { BANANA } from '@/contract/token';
import { computed, ref } from 'vue';

const balance = ref<string>('');

const mainnet = {
  chainId: 40,
  name: 'Telos',
  currency: 'TLOS',
  explorerUrl: 'https://teloscan.io',
  rpcUrl: 'https://mainnet.telos.net:443/evm'
}

const metadata = {
  name: 'Web3 Template',
  description: 'Web3 Vue template',
  url: 'https://mywebsite.com',
  icons: ['https://avatars.mywebsite.com/']
}

const modal = createWeb3Modal({
  ethersConfig: defaultConfig({ 
    metadata,
    defaultChainId: 40,
    enableEIP6963: true,
    enableInjected: true,
    enableCoinbase: true,
  }),
  chains: [mainnet],
  projectId: import.meta.env.VITE_PROJECT_ID
});

const walletProvider = modal.getWalletProvider() as Eip1193Provider;
const address = modal.getAddress();

async function getBalance(){
  if(!modal.getIsConnected()) throw Error("User disconnected")

  const ethersProvider =  new BrowserProvider(walletProvider)
  const signer = await ethersProvider.getSigner()
  const tokenContract = new Contract(BANANA, ERC20_ABI, signer)
  const tokenBalance = await tokenContract.balanceOf(address)

  balance.value = formatUnits(tokenBalance, 4);
}

</script>

<template>
  <button @click="modal.open()"> Connect Wallet </button>
  <button @click="modal.open({ view: 'Networks' })"> Open Network Modal </button>
  <button @click="getBalance()"> Get BANANA balance </button>
  <div>{{ balance }}</div>
</template>

<style scoped>
</style>
