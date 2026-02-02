<script setup>
import { ref } from 'vue'

const keyboardFirstRow = ['Q','W','E','R','T','Y','U','I','O','P']
const keyboardSecondRow = ['A','S','D','F','G','H','J','K','L']
const keyboardThirdRow = ['Z','X','C','V','B','N','M']

/* WIP
const keyboardLayout = [
    '1QWERTYUIOP',
    '2ASDFGHJKL',
    '3ZXCVBNM'
]

const keyboardArray = ref([])

const getKeyboardObject = () => {

    for(let i = 0; i < keyboardLayout.length; i++) {
        var tempArray = keyboardLayout[i]
        tempArray = tempArray.split('')
        console.log('tempArray: ' + tempArray)

        for(let i =0; i < tempArray.length - 1; i++) {
            keyboardArray.value.push({
                letter: tempArray[i + 1],
                row: tempArray[0],
                status: 'none'
            })
        }

    }

}
getKeyboardObject()
console.log(keyboardArray.value)
console.log(keyboardArray.value[0].letter)
*/

</script>



<template>
    <section id="wholeKeyboard">
        
        <div id="containKeyboard">
            <div id="keyboard" v-for="key in keyboardFirstRow">
                <button class="key">{{ key }}</button>
            </div>
        </div>
        <div>
            <div id="keyboard"  v-for="key in keyboardSecondRow">
                <button class="key">{{ key }}</button>
            </div>
        </div>
        <div>
            <div id="keyboard"  v-for="key in keyboardThirdRow">
                <button class="key">{{ key }}</button>
            </div>
        </div>

    </section>
</template>


<style scoped>


#keyboard {
    display: inline-flex;
    justify-content: center;
    align-items: center;

    width: 45px;

}

.key {
    display: inline;
    padding: 12px;
    margin-top: 10px;
}

#wholeKeyboard {
    margin-top: 2rem;
}

button {
    background-color: #777777;
    color: aliceblue;


    font-size: 1em;
    font-weight: 800;
    border-radius: 5px;
    border-width: 0px;

    transition: 0.2s ease-in-out;
}

button:hover {
    background-color: rgb(143, 143, 143);
}


.correctKey {
    background-color: #2d8823;
    transition: 0.4s;
}

.existingKey {
    background-color: #a1902a;
    transition: 0.4s;
}

.wrongKey {
    background-color: #383838;
    transition: 0.4s;
}

</style>