<script setup>



const keyboardFirstRow = ['Q','W','E','R','T','Y','U','I','O','P']
const keyboardSecondRow = ['A','S','D','F','G','H','J','K','L']
const keyboardThirdRow = ['Z','X','C','V','B','N','M']


/*
this component takes an object as a props
the array contains green and yellow letters

if keyboard includes a green/yellow letter, it displays the color
*/
</script>



<template>
    <section id="wholeKeyboard">
        
        <div>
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
    white-space: pre;
}

.key {
    display: inline;
    padding: 0.7rem;
    margin: 2.5px;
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