     jdatagrid = new jgrid(
                {
                    table: '#jgrid',
                    items:
                        [
                            { name: 'name', input_type: 'text', header_text: 'Name', attributes: [{ name: 'class', value: 'form-control' }, { name: 'data-name', value: 'data-value' }] },
                            { name: 'date_of_birth', input_type: 'date', header_text: 'Date of birth', attributes: [{ name: 'class', value: 'form-control' }] },
                            { name: 'gender', input_type: 'radio', header_text: 'Gender', data: [{ text: 'Male', value: 'M' }, { text: 'Female', value: 'F' }] },
                            { name: 'status', input_type: 'checkbox', header_text: 'Status' },
                            { name: 'subjects', input_type: 'checkbox', header_text: 'Subjects', data: [{ text: 'Html', value: 'html' }, { text: 'CSS', value: 'css' }, { text: 'Javascript', value: 'javascript' }] },
                            { name: 'class', input_type: 'select', header_text: 'Class', attributes: [{ name: 'class', value: 'form-control' }], data: [{ text: 'Class A', value: 'class_a' }, { text: 'Class B', value: 'class_b' }, { text: 'Class C', value: 'class_c' }] }
                        ],
                    is_pagination: true,
                    page_size: 10
                }
            );